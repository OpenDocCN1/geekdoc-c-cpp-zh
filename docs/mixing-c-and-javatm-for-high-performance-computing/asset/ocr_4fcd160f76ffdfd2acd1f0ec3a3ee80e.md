Unlike MPI and PJ the entire application is not run at each node. Instead only the tasks are run when needed on selected nodes. The JPFP model of the grid is as one big queue that accepts tasks. The topology of the grid is less important. Though the applications classes can be installed on all nodes, JPFP can dynamically serialize and deploy the classes when running. This simplifies development and makes it easier to configure elastic clusters with nodes that can join or leave the cluster dynamically.

Jobs can be submitted synchronously or asynchronously. JPFP has some tolerance to failures because if a node becomes unavailable it will not be used for subsequent task execution. Furthermore, each job has an expiration time that could be used to detect work that has already been dispatched but has failed to complete. JPFP also uses heartbeats to detect when nodes fail and can automatically re-queue a task onto a different node than the one that failed.

The JPFF deployment architecture has at least one JPFF server and one JPFP compute node. Nodes get their work from a server and there may be multiple nodes connected to the same server. There may be multiple servers that are connected to each other which will distribute work between them. The topology is configured by a configuration file and can be a mix of predefined connections and automatically discovered connections. Predefined connections use Transmission Control Protocol/Internet Protocol (TCP/IP). Discovered connections use User Datagram Protocol [UDP] multicast.

When the main application runs, it makes a connection to a server and is then able to submit work to the grid. Regardless of the connection relationships between servers and compute nodes, a client sees the entire grid as a simple queue. Jobs are distributed from the queue using one of several available load-balancing algorithms. It is also possible to write a custom load-balancing algorithm.

JPFP is available as open-source under an Apache 2 license. Version 3.3.4 was tested in this investigation.

# 6.2.4 GridGain

GridGain is a commercial product that evolved from an earlier open-source development by the same principal developers. It is available for three different types of grids—compute grids, data grids, and map-reduce grids. The compute grid version was used for this study.

GridGain is a very flexible framework that allows work to be distributed to an abstract grid. The grid is abstracted to a greater degree than what JPFP does. Grid nodes are all logical peers to each other and have attributes that can be used when work is dispatched. User code can attach attributes to nodes though some grid node attributes are automatically added by the system including environment variables, JVM Runtime properties, and, operating system name/machine architecture/version.

Node attributes are also dynamically updated with over 50 metrics including:

+   • average CPU load
+   • average number of waiting jobs
+   • garbage collection CPU load
+   • amount of file system free space
+   • memory usage metrics