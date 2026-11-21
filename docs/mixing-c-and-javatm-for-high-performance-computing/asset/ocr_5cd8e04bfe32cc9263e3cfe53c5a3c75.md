+   • communication message counts

+   • available number of CPUs.

In GridGain a task contains jobs. This is opposite to JPF in which jobs contain tasks. A task is an object that can be created as a subclass of one of several predefined base classes. GridGain tasks are submitted to the entire grid or a subset of the grid. A grid subset can be created by the client application by using node attributes to sub-select candidate nodes.

Work can also be submitted as a byproduct of calling methods that have been compiled with the Gridify annotation. This is very attractive for development and maintenance of more intricate applications because method calls are easy to write and understand. The framework takes over the complexities of argument and return value serialization as well as those of dispatch to the grid.

The previous frameworks utilized daemons to instantiate the application or its worker processes at various nodes. With GridGain an instance of GridGain is run at each network node. Each instance participates in the grid and can run tasks directly—additional operating system (OS) processes are not required. Client code can be run as part of one node’s GridGain instance, or the GridGain instance can be started as part of the client code. The client code accesses the entire grid via its local GridGain instance. Furthermore, it is possible to have client code at any GridGain node—each client can invoke distributed services executed among all other nodes. This is very attractive for fault tolerant computing because there does not need to be an explicit master node. The user code could detect when the current active master node fails and then can assume those responsibilities at another already active node. The algorithm for this is, of course, up to the user.

GridGain can autodeploy code to any node that needs it. Job arguments and return results are auto-serialized. The user can write custom serializers if desired. There are various types of load-balancing available including ones that factor in a node’s actual CPU load into the distribution algorithm. The work distribution algorithm can also be customized. It is also possible to customize the handler for failures although handlers are already provided that will resubmit work to a different node if one fails.

GridGain was the easiest to install and use of all the frameworks tested. As a commercial product it also has the most extensive documentation. Version 4.3.1e was used for testing.

# 6.2.5 Storm

Storm is focused on distributed streaming computation. In this model, client work is decomposed into several small computation stages that are interconnected. The input stages are called “spouts” and the others are called “bolts.” The client application is implemented as a data-flow network with these spouts and bolts interconnected in a topology that is submitted as part of a small application. Data are represented as n-tuples. The n-tuple components are composed of serializable Java objects and can be simple or as complex as needed.

The I/O relationships between the spouts and bolts define a topology that is specified by a “starting” application that submits the topology to special framework daemon named “Nimbus.” Nimbus then communicates with the Storm compute node daemons (supervisors) that will instantiate spouts and bolts as needed. The sprouts and bolts are instantiated as new OS processes with socket connections to each other.