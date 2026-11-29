# Commentary

That is, no information is supplied by the developer to the translator. The ellipsis notation is intended for use in passing a variable number of argument values (at given positions in the list of arguments) having different types. The origin of support for variable numbers of arguments was the desire to treat functions handling input/output in the same as any other function (i.e., the handling of I/O functions did not depend on special handling by a translator, such as what is needed for Pascal for the read and write functions).

Prior to the publication of the C Standard there existed a programming technique that relied on making use of information on an implementation's argument passing conventions (invariably on a stack that either grew up or down from the storage location occupied by the last named parameter). Recognizing that developers sometimes need to define functions that were passed variable numbers of arguments the C Committee introduced the ellipsis notation, in function prototypes. The presence of an ellipsis gives notice to a translator that different argument types may be passed in calls to that function. Access to any of these arguments is obtained by encoding information on the expected ordering and type, via calls to library macros, within the body of the function.

# C++

The C++ Standard does not make this observation.

# Other Languages

The need to pass variable number of arguments, having different types, is a common requirement for languages that specify functions to handle I/O (some languages, e.g., Fortran, handle I/O as part of the language syntax). Many languages make special cases for some I/O functions, those that are commonly required to input or output a number of different values of different types. Having to call a function for each value and the appropriate function used depending on the type of the value is generally thought onerous by language designers.

# Coding Guidelines

Many coding guideline documents recommend against the use of ellipsis. The view being taken that use of this notation represents an open-ended charter for uncontrolled argument passing. What are the alternative and how would developers handle the lack of an ellipsis notation? The following are two possibilities:

+   • Use file scope objects. Any number of file scope objects having any available type could be declared to be visible to a function definition and the contexts in which it is called.

+   • Use of unions and dummy parameters. In practice, most functions are passed a small number of optional arguments. A function could be defined to take the maximum number of arguments. In those cases where a call did not need to pass values to all the arguments available to it, a dummy argument could be passed. The number of different argument types is also, usually, small. A union type could be used to represent them.

In both cases the body of the function needs some method of knowing which values to access (as it does when the ellipsis notation is used).

Is the cure worse than the problem? The ellipsis notation has the advantage of not generating new interface issues, which the use of file scope objects is likely to do. The advantage to declaring functions to take the maximum number of arguments (use of union types) provides the subset of possible types that argument values may have) is that information about all possible arguments is known to readers of the function definition. The benefit of the availability of this information is hard to quantify. However, the cost (developer effort required to analyze the arguments in the call, working out which ones are dummy and which unions members are assigned to) is likely to be significant.

Recommending that developers not use the ellipsis notation may solve one perceived problem, but because of the cost of the alternatives does not appear to result in any overall benefit.

While there is existing code that does not use the macros in the <stdarg.h> header to access arguments, but makes use of information on stack layout to access arguments, such usage is rarely seen in newly written code. A guideline recommendation dealing with this issue is not considered worthwhile.