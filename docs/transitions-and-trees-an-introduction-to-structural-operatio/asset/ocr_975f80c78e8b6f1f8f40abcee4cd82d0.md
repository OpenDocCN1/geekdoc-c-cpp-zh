update next, we do not need to further modify next in the way that was necessary for the versions of the call rule that we have considered earlier. Finally, we can execute the procedure body S using the bindings known at declaration time.

# Problem 7.4

The transition rules in Table 7.4 express that we consider the formal parameter as a local variable. It is therefore possible to assign new values to the formal parameter within the body of the procedure. How can we change our model of program states to give a semantics to the version of call-by-value where there the formal parameter is considered an immutable local constant? What would the resulting operational semantics look like? Hint: First find out how to introduce declared constants into the Bump language.

# Problem 7.5

The parameter mechanism call-by-value-result lies between call-by-value and call-by-reference. Here, a new location is allocated to the formal parameter (as is the case for call-by-value) and the content of the cell is initialized to hold the value of the actual parameter. However, upon completion of the procedure call, the location of the actual parameter is then updated to hold the final value found in the location of the formal parameter (as is the case for call-by-reference). Describe a transition rule for procedure calls for this parameter mechanism. Hint: First, you will need to agree on the syntax for parameter mechanism. What can the actual parameter be?

# Problem 7.6

In Bip procedures are not mutually recursive (why not?). Modify the big-step semantics of Bip such that mutual recursion becomes possible. Illustrate our idea with a suitable example. Hint: It is a good idea to define an extension of the environment update notation that allows you to express that the bindings of several procedures can be updated simultaneously.

# 7.5 Call-by-name

The ALGOL 60 language (see also Section 1.2.1) has a lot to answer for. It was a clear improvement over FORTRAN, which was the dominant programming language at the time. Moreover, ALGOL 60 was the first programming language whose syntax was defined by a context-free grammar. Backus-Naur Form (BNF) is named after John Backus and Peter Naur, the editors of the ALGOL 60 report (Bacus and Naur, 1963). Various successor languages – including Algol W, Algol 68, Pascal, Modula and most recently Oberon – are all based directly on ideas from ALGOL 60, and several other languages are heavily inspired by features of the ALGOL family.