```
Output
Print "Loan amount: " loanAmount
Print "Interest rate: " yearlyInterest
Print "Number of years: " numberOfYears
Print "Monthly payment: " payment
```

```
Close Files
Close inData
Close outData
```

If you look at the C++ program for Mortgage, you can see that it closely resembles this solution. The names of the modules are also paraphrased as comments in the code.

The type of implementation that we've introduced here is called a flat or inline implementation. We are flattening the two-dimensional, hierarchical structure of the solution by writing all of the steps as one long sequence. This kind of implementation is adequate when a solution is short and has only a few levels of abstraction. The programs it produces are clear and easy to understand, assuming appropriate comments and good style.

Longer programs, with more levels of abstraction, are difficult to work with as flat implementations. In Chapter 8, you'll see that it is preferable to implement a hierarchical solution by using a hierarchical implementation. There we implement many of the modules by writing them as separate C++ functions, and the abstract steps in the design are then replaced with calls to those functions.

One advantage of implementing modules as functions is that they can be called from different places in a program. For example, if a problem requires that the volume of a cylinder be computed in several places, we could write a single function to perform this calculation and simply call it in each place. This gives us a semihierarchical implementation. Such an implementation does not preserve a pure hierarchy because abstract steps at various levels of the solution tree share one implementation of a module (see FIGURE 4.5). A shared module actually falls outside the hierarchy because it doesn't really belong at any one level.

Another advantage of implementing modules as functions is that you can pick them up and use them in other programs. Over time, you will build a library of your own functions to complement those that are supplied by the C++ standard library.

We will postpone a detailed discussion of hierarchical implementations until Chapter 8.

For now, our programs remain short enough for flat implementations to suffice. Chapters 5 and 6 examine topics such as flow of control, preconditions and postconditions, interface design, and side effects that you'll need to develop hierarchical implementations.

From now on, we use the following outline for the functional decompositions in our case studies, and we recommend that you adopt a similar outline in solving your own programming problems:

+   - Problem statement
+   - Input description
+   - Output description
+   - Discussion
+   - Assumptions (if any)
+   - Main module
+   - Remaining modules by levels
+   - Module structure chart