17.3.16 object state [defns.obj.state]
the current value of all non-static class members of an object (9.2)
[Note: The state of an object can be obtained by using one or more observer functions. — end note]

17.3.17 observer function [defns.observer]
a class member function (9.2.1) that accesses the state of an object of the class but does not alter that state
[Note: Observer functions are specified as const member functions (9.2.2.1). — end note]

17.3.18 referenceable type [defns.referenceable]
an object type, a function type that does not have cv-qualifiers or a ref-qualifier, or a reference type [Note: The term describes a type to which a reference can be created, including reference types. — end note]

17.3.19 replacement function [defns.replacement]
a non-reserved function whose definition is provided by a C++ program
[Note: Only one definition for such a function is in effect for the duration of the program's execution, as the result of creating the program (2.2) and resolving the definitions of all translation units (3.5). — end note]

17.3.20 repositional stream [defns.repositional.stream]
a stream (described in Clause 27) that can seek to a position that was previously encountered

17.3.21 required behavior [defns.required.behavior]
a description of replacement function and handler function semantics applicable to both the behavior provided by the implementation and the behavior of any such function definition in the program
[Note: If such a function defined in a C++ program fails to meet the required behavior when it executes, the behavior is undefined. — end note]

17.3.22 reserved function [defns.reserved.function]
a function, specified as part of the C++ standard library, that must be defined by the implementation
[Note: If a C++ program provides a definition for any reserved function, the results are undefined. — end note]

17.3.23 stable algorithm [defns.stable]
an algorithm that preserves, as appropriate to the particular algorithm, the order of elements
[Note: Requirements for stable algorithms are given in 17.5.5.7. — end note]

17.3.24 traits class [defns.traits]
a class that encapsulates a set of types and functions necessary for class templates and function templates to manipulate objects of types for which they are instantiated

17.3.25 valid but unspecified state [defns.valid]
an object state that is not specified except that the object's invariants are met and operations on the object behave as specified for its type