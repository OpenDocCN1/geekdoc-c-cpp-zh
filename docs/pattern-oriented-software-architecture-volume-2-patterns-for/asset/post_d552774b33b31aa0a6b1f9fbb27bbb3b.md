
## Structure

There are two participants in the Wrapper Facade pattern:

Functions are the building blocks of existing non-object-oriented APIs. They provide a stand-alone service or mechanism and manipulate data passed as parameters or accessed through global variables.

A wrapper facade is a set of one or more object-oriented classes that encapsulate existing functions and their associated data. These class(es) export a cohesive abstraction that provides a specific type of functionality. Each class represents a specific role in this abstraction.

The methods in the wrapper facade class(es) generally forward application invocations to one or more of the functions, passing the data as parameters. The data is often hidden within the private portion of the wrapper facade and is not accessible to client applications. Compilers can then enforce type safety because primitive data types, such as pointers or integers, are encapsulated within strongly-typed wrapper facades.

| Class | Collaborator | Class | Collaborator |
| :--- | :--- | :--- | :--- |
| Wrapper Facade | API Functions | API Function | |
| **Responsibility** | | **Responsibility** | |
| Encapsulates non-object-oriented functions and data structures with a cohesive object-oriented abstraction | | Provides a single service via a well-defined API | |

The following class diagram illustrates the structure of Wrapper Facade:

![](img/684ff3675353cc8b1d0fe86cb788627a_84_0.png)

## Dynamics

Collaborations in the Wrapper Facade pattern are often straightforward:

- The application code invokes a method on an instance of the wrapper facade.
- The wrapper facade method forwards the request and its parameters to one or more of the lower-level API functions that it encapsulates, passing along any internal data needed by the underlying function(s).

![](img/684ff3675353cc8b1d0fe86cb788627a_85_0.png)

## Implementation

This section describes the activities involved in implementing the Wrapper Facade pattern. Certain activities may require multiple iterations to identify and implement suitable wrapper facade abstractions. To reduce repetition elsewhere in the book, we present an in-depth discussion of concrete wrapper facades for mutexes, condition variables, Sockets, and threads in this section. Although this lengthens the current section somewhat, the implementation examples of other patterns in this book, including Acceptor-Connector (285), Strategized Locking (333), Thread-Specific Storage (475), and Monitor Object (399), are simplified by using these wrapper facades.

- 1 Identify the cohesive abstractions and relations among existing low-level APIs. Mature low-level APIs contain functions and data structures that define many cohesive abstractions and map cleanly onto object-oriented classes and methods. Common examples include the C APIs for Win32 synchronization and threading, POSIX network programming, and X Windows GUI event dispatching. Due to the lack of data abstraction in languages like C, however, it may not be clear how functions in these existing APIs relate to each other. The first activity in implementing the Wrapper Facade pattern is therefore to identify the cohesive abstractions and relations among existing APIs.

The original implementation of our logging server carefully uses many low-level functions that provide several cohesive operating system mechanisms, such as synchronization and network communication. The Solaris mutex_lock() and mutex_unlock() functions, for example, are associated with a mutex synchronization abstraction. Similarly, the socket(), bind(), listen(), and accept() functions play various roles in a network programming abstraction.

If existing functions and data structures have been developed as throw-away code or via piecemeal growth [FoY099], they may exhibit little or no cohesive abstractions. In this case the code should be refactored [Opd92] [FBBR099], if possible, before proceeding with the implementation of the Wrapper Facade pattern.

- 2 Cluster cohesive groups of functions into wrapper facade classes and methods. This activity defines one or more class abstractions that shield applications from low-level data representations, arbitrary variations in function syntax, and other implementation details. It can be decomposed into five sub-activities:

- 2.1 Create cohesive classes. We start by defining one or more wrapper facade classes for each group of existing non-object-oriented APIs that are related to a particular abstraction. Common criteria used to create cohesive classes include the following:

  - Coalesce functions and data with high cohesion into individual classes, while minimizing unnecessary coupling between classes. Examples of cohesive functions are those that manipulate common data structures, such as a Socket, a file, or a signal set [Ste98].

  - Identify the common and variable aspects in the underlying functions and data [Cope98]. Common aspects include mechanisms for synchronization, threading, memory management, addressing, and operating system platform APIs. Variable aspects often include the implementations of these mechanisms. Whenever possible variation in functions and data should be factored into classes that isolate variation behind uniform interfaces to enhance extensibility.

In general, if the original API contains a wide range of related functions, it may be necessary to create several wrapper facade classes to separate concerns properly.

- 2.2 Coalesce multiple individual functions into a single method. In addition to grouping existing functions into classes, it may be useful to coalesce multiple individual functions into a smaller number of methods in each wrapper facade class. Coalescing can be used to ensure that a group of lower-level functions are called in the appropriate order, as with the Template Method pattern [GoF95].

- 2.3 Automate creation and destruction operations, if possible. Lower-level APIs often require programmers to call functions explicitly to create and destroy data structures that implement instances of the API. This procedure is error-prone, however, because developers may forget to call these functions in one or more paths through their code. A more robust approach therefore is to leverage the implicit creation and destruction operation capabilities provided by object-oriented languages, such as C++ and Java. In fact, the ability to create and destroy objects automatically often justifies the use of the Wrapper Facade pattern, even if the wrapper facade methods do nothing but forward control to the lower-level function calls.

- 2.4 Select the level of indirection. Most wrapper facade classes simply forward their method calls to the underlying low-level functions, as mentioned above. If wrapper facade methods can be inlined implicitly or explicitly, there need be no run-time indirection overhead when compared to invoking the low-level functions directly. It is also possible to add another level of indirection by dispatching wrapper facade implementations using dynamically bound methods or some other form of polymorphism. In this case the wrapper facade classes play the role of the abstraction class in the Bridge pattern [GoF95].

- 2.5 Determine where to encapsulate any platform-specific variation. A common use of the Wrapper Facade pattern is to minimize platform-specific variation in application code. Although wrapper facade method implementations may differ across different operating system platforms, they should provide uniform, platform-independent interfaces. Where platform-specific variation exists it can be encapsulated via conditional compilation or separate directories:

  - Conditional compilation can be used to select among different wrapper facade class method implementations. The use of conditional compilation is inelegant and tedious when #ifdefs are scattered throughout application code. Conditional compilation may be acceptable, however, if it is localized in a few platform-
