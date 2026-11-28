class," and there will be an interface hierarchy and an implementation hierarchy. Write code fragments that are detailed enough to illustrate possible problems with type conversion. Consider ease of use, ease of programming, ease of reusing implementations and interfaces when adding a new concept to the hierarchy, ease of making changes to interfaces and implementations, and need for recompilation after change in the implementation.

+   [15] Write a version of the clone() operation from §20.3.6 that can place its cloned object in an Arena (see §11.2.4) passed as an argument. Implement a simple Arena as a class derived from Arena.

# X.22 Class Hierarchies

+   [16] (*3.5) Implement a version of a Reversi/Othello board game. Each player can be either a human or the computer. Focus on getting the program correct and (then) getting the computer player “smart” enough to be worth playing against.

+   [17] (*3) Improve the user interface of the game from §X.22[16].

+   [18] (*3) Define a graphical object class with a plausible set of operations to serve as a common base class for a library of graphical objects; look at a graphics library to see what operations were supplied here. Define a database object class with a plausible set of operations to serve as a common base class for objects stored as sequences of fields in a database; look at a database library to see what operations were supplied there. Define a graphical database object with and without the use of multiple inheritance and discuss the relative merits of the two solutions.

+   [19] (*2.5) Draw a plausible memory layout for a Radio as defined in §21.3.4. Explain how a virtual function call could be implemented.

+   [20] (*2.5) Draw a plausible memory layout for a Radio as defined in §22.2.2. Explain how a virtual function call could be implemented.

+   [21] (*2) Assume that the type-checking rules for arguments were relaxed in a way similar to the relaxation for return types so that a function taking a Derived* could override a function taking a Base*. Then write a program that would corrupt an object of class Derived without using a cast. Describe a safe relaxation of the overriding rules for argument types.

# X.23 Run-Time Type Information

+   [1] (*1) Write a template ptr_cast that works like dynamic_cast, except that it throws bad_cast rather than returning 0.

+   [2] (*2) Write a program that illustrates the sequence of constructor calls at the state of an object relative to RTTI during construction. Similarly illustrate destruction.

+   [3] (*3) Consider how dynamic_cast might be implemented. Define and implement a dcast template that behaves like dynamic_cast but relies on functions and data you define only. Make sure that you can add new classes to the system without having to change the definitions of dcast or previously-written classes.

+   [4] (*3) What information would you like to have associated with a class to be accessible at run time? Implement and association scheme as outlined in §22.5.1 as an