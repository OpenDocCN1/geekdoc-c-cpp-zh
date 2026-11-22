The original implementation of our logging server carefully uses many low-level functions that provide several cohesive operating system mechanisms, such as synchronization and network communication. The Solaris mutex_lock() and mutex_unlock() functions, for example, are associated with a mutex synchronization abstraction. Similarly, the socket(), bind(), listen(), and accept() functions play various roles in a network programming abstraction.

If existing functions and data structures have been developed as throw-away code or via piecemeal growth [FoY099], they may exhibit little or no cohesive abstractions. In this case the code should be refactored [Opd92] [FBBR099], if possible, before proceeding with the implementation of the Wrapper Facade pattern.

+   2 Cluster cohesive groups of functions into wrapper facade classes and methods. This activity defines one or more class abstractions that shield applications from low-level data representations, arbitrary variations in function syntax, and other implementation details. It can be decomposed into five sub-activities:

+   2.1 Create cohesive classes. We start by defining one or more wrapper facade classes for each group of existing non-object-oriented APIs that are related to a particular abstraction. Common criteria used to create cohesive classes include the following:

+   • Coalesce functions and data with high cohesion into individual classes, while minimizing unnecessary coupling between classes. Examples of cohesive functions are those that manipulate common data structures, such as a Socket, a file, or a signal set [Ste98].

+   • Identify the common and variable aspects in the underlying functions and data [Cope98]. Common aspects include mechanisms for synchronization, threading, memory management, addressing, and operating system platform APIs. Variable aspects often include the implementations of these mechanisms. Whenever possible variation in functions and data should be factored into classes that isolate variation behind uniform interfaces to enhance extensibility.

In general, if the original API contains a wide range of related functions, it may be necessary to create several wrapper facade classes to separate concerns properly.