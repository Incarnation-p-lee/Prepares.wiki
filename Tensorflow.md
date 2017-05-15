### Outside Component
![Architecture](http://upload-images.jianshu.io/upload_images/2254249-bf86142555d23538.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### Client
Client provide programming module, for build the compute graph. Client use __Session__ to send the compute graph to backend, with the format of GraphDef.

### Distribute Master
Depending on GraphDef fetch/feed, Distribute Master will
1. from graph backward, find the minimal-sub-graph
2. isolate the minimal-sub-graph to smaller partition-graph
3. dispatch the partition-graph to Work Server, and Work Server execute the partition-graph.

### Work Server
Work Server use available devices to execute partition-graph, invoke one of the implementation of OP kernel to finish the compute. Work Server also receive/send the compute output to other Work Server.

### Interactive
![Interactive](http://upload-images.jianshu.io/upload_images/2254249-821e1cb7f3fbb146.png?imageMogr2/auto-orient/strip%7CimageView2/2)

From Session, Client send the GraphDef(.Protobuf) to Distribute Master. Distribute Master convert to partition-graph, before dispatch to Work Server, it will do some graph optimization, like CSE, Const folding. Distribute Master also cache the partition graph for reusing.

![Partition Graph](http://upload-images.jianshu.io/upload_images/2254249-5c0b9b1d06c870c0.png?imageMogr2/auto-orient/strip%7CimageView2/2)

### Work Server
![Work Server](http://img.blog.csdn.net/20170309125800676)

For each Task, it got one related Worker, the Worker will
1. Take care of the request from Master
2. Schedule the implementation of Op kernel implement, and execute local sub-graph
3. Communication between Tasks

Worker dispatch OP to local device and execute Kernel implement concurrently. Tensorflow will do some optimization for the SEND/RECV.
1. Local CPU and GPU, use cudaMemcpyAsync
2. Local GPU and GPU, DMA.
For data between Tasks, communication over gRPC(TCP) and RDMA(converged Ethernet)

### Edge
1. Edge have precursor and successor, the data transmit in edge with Tensor, tensor_id == op_name:src_output
2. Edge->src_output: the index of output edge of precursor node.
3. Edge->dst_input:  the index of input edge of successor node.

### Node
1. Node have in_edges and out_edges
2. Node have NodeDef and OpDef, NodeDef has device info, Op attributes, OpDef hold Op metadata.

### Session
##### Python part
1. Create Session
2. Session.run(fetches, feed_dict) -> Session._extend_graph(graph) -> Session.TF_Run(feeds, fetches, targets)
3. Close Session
4. Destroy Session

##### C++ part
1. Based on Targe, Create different Session
2. Session.Create(graph)
3. Session.Extend(graph)
4. Session.Run(inputs, outputs, targets)
5. Close Session
6. Destroy Session
![Create Session](http://img.blog.csdn.net/20170321160444813)
![Create Session C++](http://img.blog.csdn.net/20170321160516617)

Then python prepare the feed, fetch list, and transmit to backend Session.Run, the backend cut the full-compute-graph, and got client graph. The runtime will start devices allocation algorithm, if the node cross the deivces, split the edge and insert the SEND/RECV node. At last, register the Partition graph to related devices and start to run.
![Run step](http://img.blog.csdn.net/20170321160648861)

-------------------------

### Graph
Tensorflow convert the topo structure to one compute graph, each node can be a kind of OP.

###### GraphDef Protobuf definition
```
GraphDef (core/framework/graph.proto) -> core/framework/*.proto
  - NodeDef: node
      - string:                 name
      - string:                 op
      - string:                 input
      - string:                 device
      - map<string, AttrValue>: attr
  - FunctionDefLibrary: library
      - FunctionDef: function
          - OpDef: signature
          - Node:  node
              - string:                 ret
              - string:                 op
              - string:                 arg
              - string:                 dep
              - map<string, AttrValue>: attr
      - GradientDef: gradient
          - string: function_name
          - string: gradient_name

Graph => GraphDef Graph::ToGraphDef()                  tensorflow/core/graph/graph.cc
GraphDef => Graph ConvertGraphDefToGraph()             tensorflow/core/graph/graph_constructor.cc
Node => NodeDef   GraphConstructor::MakeNode(node_def) tensorflow/core/graph/graph_constructor.cc

Graph tensorflow
Graph tensorflow/core/graph/graph.h
  - Node: nodes_
      - int:        id_
      - int:        cost_id_
      - NodeClass:  class_
      - bool:       is_host_send_
      - bool:       is_host_recv_
      - EdgeSet:    in_edges_
      - EdgeSet:    out_edges_
      - Properties: props_
      - string:     assigned_device_name_
  - Edge: edges_
      - Node: src_
      - Node: dst_
      - int:  id_
      - int:  src_output_
      - int:  dst_input_
  - Node: free_nodes_
  - Edge: free_edges_
  - OpRegisterInterface: ops_
  - ToGraphDef()
 
```

Graph can be executed by any node with feed, and the output node with fetch.
![Partial Graph](https://pic1.zhimg.com/v2-6924ff81e755b24b500263ed76d73a3c_b.png)
```
result = sess.run(f, feed_dict = {c: input})
```
Graph partial execution will find the minimum-transitive-closure of feed and fetch node. That can be a kind of subgraph.
1. Function RewriteGraphForExecution() generate the subgraph. (tensorflow/core/graph/subgraph.cc)
2. Function PruneForReverseReachability() cut the graph to subgraph. (tensorflow/core/graph/algorithm.cc)

###### Graph Device Allocation
Each node of graph has one device number, indicate that the device will executing the node. Tensorflow has automatically algorithm for allocating devices.

__Simple Placer__
