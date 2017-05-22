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
```python
result = sess.run(f, feed_dict = {c: input})
```
Graph partial execution will find the minimum-transitive-closure of feed and fetch node. That can be a kind of subgraph.
1. Function RewriteGraphForExecution() generate the subgraph. (tensorflow/core/graph/subgraph.cc)
2. Function PruneForReverseReachability() cut the graph to subgraph. (tensorflow/core/graph/algorithm.cc)

###### Graph Device Allocation
Each node of graph has one device number, indicate that the device will executing the node. Tensorflow has automatically algorithm for allocating devices.

##### Distributed Tensorflow
1. Distributed Tensorflow create a cluster of Tensorflow servers.
2. A Tensorflow __cluster__ is a set of __task__, that participate in the distributed execution of Graph.
3. Each __task__ is a instance of tr.train.Server
4. Each Tensorflow __server__ contains a __master__(for creating session), and a __worker__(for executing OP) in the graph.
5. A __cluster__ can also be divided into one or more __jobs__, where each contains one or more __task__.
6. Cluster's __tasks__ will communicate with each other for sync, parameters update, ..etc.

To create a __cluster__, you can start one Tensorflow __server__ per-task in the cluster. Each __task__ typically runs on a different machine, in each __task__:
1. Create a tf.train.ClusterSpec, describes all of the tasks in the cluster. This should be the same for each __task__.
2. Create a tf.train.Server, and passing the f.train.ClusterSpec to the constructor, and identifying the local task with a __job__ name and __task__ index.

###### Create A tf.train.ClusterSpec
The cluster specification dictionary maps job names to lists of network address.
```python
tf.train.ClusterSpec({"local": ["localhost:2222", "localhost:2223"]})
# Available Tasks
# /job:local/task:0
# /job:local/task:1

tf.train.ClusterSpec({
    "work": [
        "worker_0.example.com:2222",
        "worker_1.example.com:2222",
        "worker_2.example.com:2222",
    ],
    "ps": [
        "ps_0.example.com:2222",
        "ps_1.example.com:2222",
    ],
# Available Tasks
# /job:worker/task:0
# /job:worker/task:1
# /job:worker/task:2
# /job:ps/task:0
# /job:ps/task:1
```

###### Create A tf.train.Server
Each __task__ is a instance of tr.train.Server. A tf.trains.Server object contains a set of local devices, and A set of connections to other tasks in its tf.train.ClusterSpec. Also tf.train.Server contains a tf.Session for distributed computation.

Each tf.train.Server is a member of a specific named job, and has a task index with that job. A server can communicate with any other server in the cluster.
```python
# In task 0:
cluster = tf.train.ClusterSpec({"local": ["localhost:2222", "localhost:2223"]})
server = tf.train.Server(cluster, job_name="local", task_index=0)

# In task 1:
cluster = tf.train.ClusterSpec({"local": ["localhost:2222", "localhost:2223"]})
server = tf.train.Server(cluster, job_name="local", task_index=1)
```
###### Specifying distributed devices in your module
To place OP on a particular process, with tf.device function
```python
with tf.device("/job:ps/task:0"):
  weights_1 = tf.Variable(...)
  biases_1 = tf.Variable(...)

with tf.device("/job:ps/task:1"):
  weights_2 = tf.Variable(...)
  biases_2 = tf.Variable(...)

with tf.device("/job:worker/task:7"):
  input, labels = ...
  layer_1 = tf.nn.relu(tf.matmul(input, weights_1) + biases_1)
  logits = tf.nn.relu(tf.matmul(layer_1, weights_2) + biases_2)
  # ...
  train_op = ...

with tf.Session("grpc://worker7.example.com:2222") as sess:
  for _ in range(10000):
    sess.run(train_op)
```

###### Replicated Training
For distributed tensorflow, or __Data Paralellism__, involved multiple tasks in a worker job, and training the same model on different mini-batches of data, updating shared parameters hosted in one or more task in a ps job. Possible approaches include but not limited to:
1. In-graph replication: The client build a single tf.Graph contains one set of parameters(in variable node pinned to /job:worker), and copied multiple times of the module(each pinned to different task in /job:work)
2. Between-graph replication: there is a separate client for each /job:worker task. Each client build a similar graph containing the parameters(pinned to /job:ps), and a single copy of the computation part of the module, pinned to the local task in /job:worker.
3. Asynchronous training: each replication of graph has an independent training loop, that executes without coordination
4. Synchronous training: All of replication read the same value for current parameters, compute gradients in parallel, and apply them together.

--------------

### Distributed Session::Run()
```c++
// tensorflow/core/distributed_runtime/rpc/grpc_session.cc
Status GrpcSession::Run() 
    Status GrpcSession::RunHelper()
        RunStepRequest::add_feed()   <- inputs
        RunStepRequest::add_fetch()  <- output_tensor_names
        RunStepRequest::add_target() <- target_node_names
        Status GrpcSession::RunProto()
            // tensorflow/core/distributed_runtime/local_master.cc 
            tensorflow::LocalMaster::RunStep ()
                // tensorflow/core/distributed_runtime/master.cc
                tensorflow::Master::RunStep()

            // tensorflow/core/distributed_runtime/rpc/grpc_remote_master.cc
            GrpcRemoteMaster::Status RunStep()
                // tensorflow/core/distributed_runtime/rpc/grpc_master_service_impl.cc
                ::grpc::Status MasterService::Stub::RunStep()
                //
                // no idea here.
                //
                    // tensorflow/core/distributed_runtime/rpc/grpc_master_service.cc
                    void RunStepHandler()
                        // tensorflow/core/distributed_runtime/master.cc
                        void Master::RunStep()
                            // tensorflow/core/distributed_runtime/master_session.cc
                            Status MasterSession::Run()
                                Status MasterSession::DoRunWithLocalExecution()
                                    Status MasterSession::BuildAndRegisterPartitions()
                                        Status MasterSession::ReffedClientGraph::RegisterPartitions()
                                            Status MasterSession::ReffedClientGraph::DoBuildPartitions()
                                                // tensorflow/core/graph/graph_partition.cc
                                                Status Partition()
                                            Status MasterSession::ReffedClientGraph::DoRegisterPartitions()
                                    Status MasterSession::ReffedClientGraph::RunPartitions()
                                        // tensorflow/core/distributed_runtime/rpc/grpc_remote_worker.cc
                                        void RunGraphAsync()
                                            void IssueRequest()
                                            //
                                            // no idea
                                            //
                                                // tensorflow/core/distributed_runtime/rpc/grpc_worker_service.cc
                                                void RunGraphHandler()
                                                    void Schedule()
                                                        // tensorflow/core/lib/core/threadpool.cc
                                                        void ThreadPool::Schedule()
                                                            // tensorflow/core/distributed_runtime/worker.cc
                                                             void Worker::RunGraphAsync()
                                                                 void Worker::DoRunGraph()
                                                                     // tensorflow/core/distributed_runtime/graph_mgr.cc
                                                                     void GraphMgr::ExecuteAsync()
                                                                         Rendezvous* rendezvous = worker_env_->rendezvous_mgr->Find(step_id);
                                                                         Status s = SendInputsToRendezvous(rendezvous, in);
                                                                         void GraphMgr::StartParallelExecutors()
                                                                             // tensorflow/core/distributed_runtime/graph_mgr.cc
                                                                             ExecutorBarrier* barrier = new ExecutorBarrier()
                                                                                 void GraphMgr::BuildCostModel()
                                                                             args.runner = std::bind(&thread::ThreadPool::Schedule, pool, _1);
                                                                             for (const auto& unit : item->units) { unit.root->RunAsync(args, barrier->Get()); }
                                                                                 // tensorflow/core/common_runtime/executor.cc
                                                                                 // tensorflow/core/common_runtime/device.h
                                                                                 virtual Status FillContextMap()
                                                                                 // tensorflow/core/common_runtime/executor.cc
                                                                                 void ExecutorState::ScheduleReady()
                                                                                     for (auto& tagged_node : ready) { runner_([=]() { Process(tagged_node, scheduled_usec); }); }
                                                                                      void ExecutorState::Process()
                                                                                           Status ExecutorState::PrepareInputs()
                                                                                           if (item.kernel_is_async) {
                                                                                               // Async compute
                                                                                           } else {
                                                                                               // Sync compute
                                                                                           } 
             
```

#### Directed Session::Run()
![Directed Session](http://readcode.b0.upaiyun.com/attach/image/20160613/1465822198662340183.jpg)

#### Distributed Session::Run()
![Distributed Session](http://readcode.b0.upaiyun.com/attach/image/20160613/1465822256164331713.jpg)