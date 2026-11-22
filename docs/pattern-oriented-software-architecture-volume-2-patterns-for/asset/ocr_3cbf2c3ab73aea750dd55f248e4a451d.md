![](bbox=[0.1, 0.1, 0.9, 0.38])

# Implementation

There are six activities involved in implementing the Asynchronous Completion Token pattern. These activities are largely orthogonal to the implementations of initiators, services, and completion handlers, which are covered by other patterns, such as Proxy [GoF95] [POSA1], Proactor, or Reactor (179). This section therefore focuses mainly on Implementing ACTs, the protocol for exchanging ACTs between initiators and services, and the steps used to demultiplex ACTs efficiently to their associated completion handlers.

+   1 Define the ACT representation. The representation of an ACT should be meaningful for an initiator and its completion handler, but opaque to a service. Three common ACT representations:

+   • Pointer ACTs. ACTs are often represented as pointers to programming language constructs, such as pointers to completion handler objects in C++ or references to completion handler objects in Java. In C++, for example, when an initiator initiates an operation on a service, it can create a completion handler ACT object and cast its address to a void pointer. This pointer is then passed to the service via the asynchronous operation call. Pointer ACTs are used primarily to pass ACTs among initiators and services running on relatively homogeneous platforms, such as those on which pointers have the same number of bytes. It may be necessary therefore to use portability features, such as typedefs or macros, to ensure a uniform representation of pointers throughout heterogeneous distributed systems.