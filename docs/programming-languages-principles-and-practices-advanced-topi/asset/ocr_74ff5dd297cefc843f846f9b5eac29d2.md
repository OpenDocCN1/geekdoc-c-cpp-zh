3.16 Write a Scheme list representation for the binary search tree shown in Figure 3.11.

![](bbox=[0.33, 0.16, 0.45, 0.21])

Figure 3.11 Binary search tree for Exercise 3.16

3.17 Write an insert procedure in Scheme for the binary search tree data structure described in Section 3.3.2.

3.18 Try to write a tail-recursive version of the append function in Scheme. What problems do you encounter? Can you think of a representation that would make this easier?

+   3.19 (a) Give an algebraic specification for the ADT List with the following operations, and with properties as in Scheme: car, cdr, cons, nullI?, makenullI.
+   (b) Write a C++ or Java class, or an Ada package to implement the ADT of (a).
+   (c) Use your implementation of the List ADT in (b) to write a “tiny Scheme” interpreter, that is, an interpreter that has only the ADT list functions as available operations and only has numbers as atoms.

3.20 In Section 3.2.6 we defined the make--double higher-order function in Scheme. What functions are returned by (make--double -) and (make--double / )?

3.21 Scheme does not have a built-in filter function. Like map, filter is a higher-order function that expects a function and a list as arguments and returns a list of results, but the function argument to filter is a predicate or Boolean function of one argument. filter uses the predicate to test each element in the list and returns a list of just those elements that pass the test. Define a filter function in Scheme.

+   3.22 (a) Give an example to show that Scheme does not curry its functions.
+   (b) Write a Scheme higher-order function that takes a function of two parameters as its parameter and returns a curried version of the function.

3.23 List the ML types for all the functions in Exercise 3.8.

3.24 Write an ML function that determines the length of any list. Show how an ML system can determine the type of the length function using pattern matching.

3.25 List the Haskell types for all the functions in Exercise 3.8.

+   3.26 Write Haskell list comprehensions for the following lists: (a) all integers that are squares, (b) all Pythagorean triples (see Exercise 3.8), and (c) all perfect numbers (a perfect number is the sum of all of its proper factors).

+   3.27 (a) Write functions to test whether ML and Scheme use short-circuit evaluation for Boolean expressions.
+   (b) Why do we not need to test Haskell to answer this question for that language?

3.28 When a function is defined using pattern matching in ML, the text mentions that an ML system may complain if cases are left out of the definition. Such missing cases imply the function is partial. Discuss the advantages and disadvantages of requiring all functions to be total in a programming language.

3.29 The fact function defined in this chapter for ML and Scheme is in fact partial, yet an ML translator will not discover this. Why?