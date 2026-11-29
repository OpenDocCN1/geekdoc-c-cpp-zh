+   - other types, at file scope, reference these types in their own declaration.

Identifiers declared as functions must appear at file scope in those cases where two or more functions have a mutual calling relationship. This issue is discussed elsewhere.

Any program using file scope objects can be written in a form that does not use file scope objects. This can be achieved either by putting all statements in the function main, or by passing, what were file scope, objects as parameters. Are these solutions more cost effective than what they replaced? The following is a brief discussion of some of the issues.

The following are some of the advantages of defining objects at file scope (rather than passing the values they contain via parameters):

+   - Efficiency of execution. Accessing objects at file scope does not incur any parameter passing overheads. The execution-time efficiency and storage issues are likely to be a consideration in a freestanding environment, and unlikely to be an issue in a hosted environment.

+   - Minimizes the cost of adding new function definitions to existing source code. If the information needed by the new function is not available in a visible object, it will have to be passed as an argument. The function calling the new function now has a requirement to access this information, to pass it as a parameter. This requirement goes back through all call chains that go through the newly created function. If the objects that need to be accessed have file scope, there will be no need to add any new arguments to function calls and parameters to existing function definitions.

In some cases using parameters, instead of file scope objects, can dramatically increase the number of arguments that need to be passed to many functions; it depends on how information flows through a program. If the flow is hierarchical (i.e., functions are called in a tree-like structure), it is straightforward to pass information via parameters. If the data flow is not hierarchical, but like an undirected graph: with both x and y calling a, it is necessary for p to act as key holder for any information they need to share with a. The degree to which information flow and control flow follow each other will determine the ease, or complexity, of using parameters to access information. The further up the call chain the shared calling function, the greater the number of parameters that need to be passed through.

The following are some of the disadvantages of defining objects at file scope:

+   - Storage is used for the duration of program execution.

+   - There is a single instance of object. Most functions are not recursive, so separate objects for nested invocations of a function are not usually necessary.

+   - Reorganizing a program by moving function definitions into different translation units requires considering the objects they access. These may need to be given external linkage.

![](bbox=[0.25, 0.73, 0.75, 0.87])

Figure 407.1: Some of the ways in which a function can be called—a single call from one other function; called from two or more functions, which in turn are all called by a single function; and called from two or more functions whose nearest shared calling function is not immediately above them.