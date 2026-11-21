
![](img/ee6f45e0bb55740277c3dd78c38f2d88_238_0.png)

Figure 9.2: Task-based Process Architecture Examples

The remainder of this section briefly examines several alternative process architectures in each category.

### 9.2.1. Examples of Task-based Process Architectures

Task-based process architectures associate processes* with clusters of one or more protocol tasks. Two common examples of task-based process architectures are Layer Parallelism and Functional Parallelism. The primary difference between these two process architectures involves the granularity of the protocol processing tasks. Protocol layers are generally more coarse-grained than protocol tasks since they cluster multiple tasks together to form a composite service (such as the end-to-end transport service provided by the ISO OSI transport layer).

As shown in Figure 9.2 (1), Layer Parallelism associates a separate process with each layer (e.g., the presentation, transport, and network layers) in a protocol stack. Certain protocol header and data fields have meanings only to a protocol stack layer. As traffic flows through a pipe of layers in a protocol stack, buffering as well as flow control may be necessary within a protocol stack if processing activities in each layer

> *In this paper, the term "processes" is used to refer to a series of instructions executing within an address space; this address space may be shared with other processes. Different terminology (such as lightweight processes or threads) has also been used to denote the same basic concepts.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_239_0.png)

Figure 9.3: Message-based Process Architecture Examples

execute at different rates.

Functional Parallelism associates a separate process with various protocol tasks (such as header composition, acknowledgement, retransmission, segmentation, reassembly, and routing). As shown in Figure 9.2 (2), these protocol tasks execute in parallel and communicate by passing control messages and data messages to each other to coordinate parallel protocol processing.

### 9.2.2. Examples of Message-based Process Architectures

Message-based process architectures associate processes with messages, rather than with protocol layers or protocol tasks. Two common examples of message-based process architectures are Connectional Parallelism and Message Parallelism. The primary difference between these process architectures involves the point at which messages are demultiplexed onto a process. Connectional Parallelism demultiplexes all messages bound for the same connection onto the same process, whereas Message Parallelism demultiplexes messages onto any available process. Connectional Parallelism uses a separate process to handle messages associated with each connection. As shown in Figure 9.3 (1), connections C1, C2, C3, and C4 result in separate processes that execute a stack of protocol tasks in parallel associated with their respective connection. Within a connection, multiple protocol tasks are invoked sequentially on each message flowing through the protocol stack. Outgoing messages generally borrow the thread of control from the application process and use it to escort messages down a protocol stack. For incoming messages, a network interface or packet filter typically performs demultiplexing operations to determine the correct process to associate with each message.

Message Parallelism associates a separate process with every incoming or outgoing message. As illustrated in Figure 9.3 (2), a process receives a message from an application or network interface and escorts that message through the protocol processing tasks in the protocol stack. As with Connectional Parallelism, outgoing messages typically borrow the thread of control from the application that initiated the message transfer.

### 9.2.3. Related Work

A number of studies have investigated the performance characteristics of task-based process architectures that ran on either message passing or shared memory platforms. 5 measured the performance of several implementations of the transport and session layers in the ISO OSI reference model using an ADA-like rendezvous-style of Layer Parallelism in a nonuniform access shared memory multiprocessor platform. 6 measured the performance of Functional Parallelism for presentation layer and transport layer functionality on a shared memory multiprocessor platform. 7 measured the performance of a de-layered, function-oriented transport system using Functional Parallelism on a message passing transputer multiprocessor platform.

Other studies have investigated the performance characteristics of message-based architectures. All these studies utilized shared memory platforms. 8 measured the performance of the TCP, UDP, and IP protocols using Message Parallelism on a uniprocessor platform running the 2-kernel. 9 examined performance issues in parallelizing TCP-based and UDP-based protocol stacks using a multiprocessor version of the x-kernel. 4 measured the performance of the ISO OSI protocol stack, focusing primarily on the presentation and transport layers using Message Parallelism. 10 measured the performance of the TCP/IP protocol stack using Connectional Parallelism in a multiprocessor version of System V STREAMS.

This paper extends existing work by measuring the performance of several concurrent task-based and message-based process architectures in a common environment. Furthermore, our experiments report on the impact of both context switching and synchronization overhead on connection subsystem performance. In addition to measuring data link, network, and transport layer performance, our experiments also measure presentation layer performance. The presentation layer is widely considered to be a major bottleneck in high-performance communication subsystems 11.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_241_0.png)

Figure 9.4: Class Categories in the ASX Framework

## 9.3. AN OBJECT-ORIENTED FRAMEWORK FOR PROCESS ARCHITECTURE EXPERIMENTATION

To facilitate controlled experiments with alternative process architectures, we have developed an object-oriented communication framework called the “ADAPTIVE Service eXecutive” (ASX). This framework is an integrated collection of components that provide an infrastructure for developing and testing protocol stacks within communication sub-systems.

The term “component” is used in this paper to refer to a precisely defined abstraction in a communication subsystem. Components in the ASX framework are described below and include classes, class inheritance hierarchies, class categories, and objects related to communication protocol stacks.

After applying a number of alternative designs, we identified and implemented the class categories illustrated in Figure 9.4. A class category is a collection of components that collaborate to provide a set of related services. A protocol stack may be configured by combining components in each of the following Stream, Concurrency, and Protocol Configurator class categories via C++ language features such as inheritance, object composition, and template instantiation:

- Stream class category – Components in this category are responsible for coordinating the installation-time and run-time configuration of Streams, which are collections of hierarchically-related protocol tasks that are composed to form communication protocol stacks.
- Concurrency class category – Components in this category are responsible for spawning, executing, synchronizing, and gracefully terminating protocol tasks that execute concurrently using one or more threads of control.
- Protocol Configurator class category – Components in this category are responsible for dynamically linking or unlinking protocol tasks into or out of the address space of a communication subsystem at run-time.

The lines connecting the class category in Figure 9.4 indicate dependency relationships. For example, protocol-specific components that implement a particular protocol stack are dependent upon the Stream components. In turn, the Stream components depend on the Protocol Configurator component, which provides support for dynamic configuration and reconfiguration of protocol components. Since components in the Concurrency class category are used throughout the protocol-specific and protocol-independent portions of the ASX framework, they are marked with the global adornment to simplify the figure.

The ASX framework helps control for several confounding factors such as protocol functionality, concurrency control strategies, application traffic characteristics, and ASX framework interfaces. In the experiments described in Section 9.4, where the ASX framework is used to hold protocol functionality fixed, the ASX framework allows the process architecture to be systematically altered in a controlled manner.

The ASX framework incorporates concepts from several existing communication frameworks such as System V STREAMS 12, the z-kernel 8, and the Conduit 13. These frameworks contain tools that support flexible configuration of communication subsystems. These tools support the interconnection of building-block protocol components (such as message managers, timer-based event dispatchers, and connection demultiplexers 8 and other reusable protocol mechanisms 14) to form protocol stacks. In addition to supplying building-block protocol components, the ASX framework also extends the features provided by existing communication frameworks. In particular, the ASX framework provides features that decouple protocol-specific functionality from the following structural and behavioral characteristics of a communication subsystem:

- The type of locking mechanisms used to synchronize access to shared objects
- The use of message-based and task-based process architectures
- The use of kernel-level vs. user-level execution agents

These ASX framework components simplify development of and experimentation with protocol stacks that are functionally equivalent, but possess significantly different process architectures.

The remainder of this section describes the main components in each of the ASX framework's class categories. Throughout the paper, components in the ASX framework are illustrated with Booch notation. Solid clouds indicate objects; nesting indicates composition relationships between objects; and undirected edges indicate a link exists between two objects. Dashed clouds indicate abstract classes; and an undirected edge with a small arrow at one end indicates either a composition or a uses relation between two classes. Solid rectangles indicate class categories, which combine a number of related classes into a common name space.
