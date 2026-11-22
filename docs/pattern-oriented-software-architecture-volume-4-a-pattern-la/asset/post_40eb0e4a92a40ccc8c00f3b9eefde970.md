
## Interpreter

When designing a COMMAND PROCESSOR (343) that receives request messages, or a COMMAND (412) or COMPONENT CONFIGURATOR (490) that receives script-based configuration parameters, or—more generally—a parameterizable ENCAPSULATED IMPLEMENTATION (313) ... ... a mechanism is needed to interpret the data or scripts and execute the right services on the component

Some problems are often resolved via interpretation rather than by precompiled algorithms. For example, searching for strings that match a particular pattern can be resolved by interpreting regular expressions. Interpreting an input stream or a data model in a little domain-specific language, however, requires grammar representation and an implementation of execution semantics.

Automated code-generation language processing tools, such as lex, yacc, Boost.Spirit, and ANTLR support parsing the source of a language, but they do not necessarily address representation of the abstract syntax tree or the execution of the code. For little languages [Ben86], such as a shell based on single-line commands, intermediate representation is not necessary, and direct execution is possible, even bypassing the need for a more formal parsing stage. Languages with control structures or context-free grammars cannot be run so easily or directly off the back of a stream of lexing or parsing events.

Therefore:
Introduce an interpreter that represents the grammar of the language and its execution. The interpreter is a whole-part hierarchy of classes, typically with one class per grammar rule.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_477_0.png)

The concrete dependencies between the expressions of the language form the basis of its abstract syntax tree. Clients need to address lexical analysis and parsing, and the tree structure forms the basis of the INTERPRETER model. Leaves define the terminal expressions in the grammar, non-leaves the non-terminal expressions, which consist of multiple sub-expressions. Sub-expressions can be either non-terminal or terminal.

The root of the tree represents the most general non-terminal expression of the language and thus defines its entry point for execution. After all sub-expressions are interpreted, the root assembles the final interpretation of the received sentence and returns it to the caller of the interpreter.

♦♦♦♦

An INTERPRETER design defines a direct and convenient way to represent and interpret grammars for little languages, such as structured messages and scripts, and thus avoids the complexities of more sophisticated representation models. The more complex is the grammar to be represented, however, the less practical an INTERPRETER arrangement becomes, because for each rule in the grammar there is a separate class to implement and maintain. Other approaches such as separate the concerns of interpretation from those of grammar, such as automated code-generation language processing tools, may therefore become simpler in practice.

Typically, the syntax tree of the represented language is realized as a COMPOSITE (319), to provide an infrastructure for managing the structure of—and the interactions within—recursive whole-part hierarchies of objects of similar type. Functionality that operates on the entire object hierarchy of the interpreter, such as syntax checking, type checking, and generation of output, can be localized within a VISITOR (447), to avoid it being scattered across the interpreter's construct classes.

The INTERPRETER structure is stateless with respect to any given execution: execution state is expressed in a CONTEXT OBJECT (416) that is passed into the methods of an INTERPRETER arrangement.

## Interceptor

When implementing the Requestor (242) or Invoker (244) parts of communication middleware, a Command Processor (343), or—more generally—an Encapsulated Implementation (313) ... it may be necessary to add out-of-band service extensions to a component or framework.

It can be hard to anticipate how the behavior of a framework may need to be tailored for different environments or applications. Features and attributes of an otherwise stable core set of services may need adaptation or extension. However, some behavioral modifications might cross-cutting and associated with certain uses for all objects rather than just a few specific objects.

For example, communication middleware must provide remote IPC services, but not every user requires load-balanced communication or the same security policy. A gradual integration of such service extensions into a middleware framework may not be practical, as it will bloat both functionality and code over time, and all users (and developers) will incur the overhead of many rarely used extensions. Moreover, the original developers or maintainers of a middleware framework may not have made the most appropriate choice when implementing certain extensions. Yet some applications will need to integrate out-of-band service extensions into a middleware framework to meet their particular requirements.

Therefore: Allow users to tailor a software framework by registering out-of-band service extensions via predefined callback interfaces, known as ‘interceptors,’ then let the framework trigger these extensions automatically when specific events occur.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_479_0.png)

The interceptors realize predefined callback interfaces to implement service extensions that process occurrences of the events in a (user-)specific manner. Interceptors must register with the framework so that it will notify them when events of interest occur. When an interceptor is notified by the framework, it executes its out-of-band functionality. Control flow returns to the framework after the interceptor finishes its execution.

An INTERCEPTOR infrastructure supports the configuration of a framework, or components within a framework, with new and unanticipated features that only a few applications need, without incurring significant overhead for applications who do not use these features. The framework thus stays lean, offering only the core functionality needed by all users, thereby improving its usability and commonality. The distinct separation of framework and interceptors also allows independent variation and evolution of core functionality and service extensions.

The high degree of flexibility supported by an INTERCEPTOR design can also incur some costs, however. For example, the infrastructure for notifying interceptors is always executed when relevant events occur, even if no concrete interceptor is registered with the framework. This may incur excessive time and space overhead if there are many interception points and many events. In addition, the framework has no direct control over registered interceptors and is unaware of their operational qualities. It is therefore hard to specify a precise contract for the framework with regard to its performance and behavior in the event of errors or security holes caused by interceptors.

To realize an INTERCEPTOR arrangement, first select all events internal to the product on whose occurrence users are likely want to perform out-of-band service extensions. For example, in an Object Request Broker (ORB) clients often require transaction or security support before and after marshaling and demarshaling service requests. Partition the selected events into two sets: a reader set and a writer set. When events from the reader set occur, users are only allowed to obtain information about the event. Intervention of the product's control flow is prohibited, which supports product stability. When events from the writer set occur, users are also allowed to modify the state of the product: this supports sophisticated service extensions, but can corrupt state in the product or cause misbehavior. Group related events into disjoint interception groups, for example events that deal with request sending in an ORB, because it is likely that users want to execute the same out-of-band behavior in response these events.

For each interception group, define an interceptor callback interface, an Explicit Interface (281) that specifies one method for each of the group's events. Concrete interceptors derive from these interfaces to implement specific out-of-band service extensions. Ideally interceptors should catch and handle all internal failures before they return, but a robust Interceptor implementation should not assume this and should assume the worst, or risk failure rather than resilience in the face of faulty interception.

When an interceptable event occurs in the framework, notify the corresponding interceptors via a dispatcher. The necessary notification chain can be implemented via two Observer (405) arrangements. The framework is a publisher to which dispatchers subscribe, to be notified about the occurrence of particular events. Each dispatcher is also a publisher to which interceptors subscribe, to be called back when events of interest occur so that they can execute their functionality. Within the dispatchers, implement an appropriate interceptor callback policy, such as the order in which interceptors register, or interceptor priorities. The main benefit of introducing a dispatcher rather than letting the framework notify interceptors directly is that it keeps the product's design and implementation independent of interceptor callback interfaces, as well as of the interceptor registration and notification infrastructure.

When a framework calls back to an interceptor it can pass along a Context Object (416) containing information about the event that occurred. This design allows the interceptor to adapt its behavior depending on the current execution context of the framework.

Two specific types of Interceptor are Intercepting Filters [ACM01] and Invocation Interceptors [VKZ04]. An Intercepting Filter allows service requests on a component to be intercepted and manipulated before they are executed. An Invocation Interceptor supports the injection of optional infrastructure functionality into interprocess communication, such as for load balancing and security.
