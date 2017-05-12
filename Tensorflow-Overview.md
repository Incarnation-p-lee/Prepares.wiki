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
![Work Server](http://upload-images.jianshu.io/upload_images/2254249-cc60fb203ffdb9f7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
For each Task, it got one related Worker, the Worker will
1. Take care of the request from Master
2. Schedule the implementation of Op kernel implement, and execute local sub-graph
3. Communication between Tasks

Worker dispatch OP to local device and execute Kernel implement concurrently. Tensorflow will do some optimization for the SEND/RECV.
1. Local CPU and GPU, use cudaMemcpyAsync
2. Local GPU and GPU, DMA.
For data between Tasks, communication over gRPC(TCP) and RDMA(converged Ethernet)

