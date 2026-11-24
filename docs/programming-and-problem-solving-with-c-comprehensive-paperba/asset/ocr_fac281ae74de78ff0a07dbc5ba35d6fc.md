If the matched items are not of the same data type, implicit type coercion takes place. For example, if a parameter is of type `int`, an argument that is a `float` expression is coerced to an `int` value before it is passed to the function. As usual in C++, you can avoid unintended type coercion by using explicit type cast or, better yet, by not mixing data types at all.

As we have stressed, a value parameter receives a copy of the argument and, therefore, the caller's argument cannot be accessed directly or changed. When a function returns, the contents of its value parameters are destroyed, along with the contents of its local variables. The difference between value parameters and local variables is that the values of local variables are undefined when a function starts to execute, whereas value parameters are automatically initialized to the values of the corresponding arguments.

Because the contents of value parameters are destroyed when the function returns, they cannot be used to return information to the calling code. What if we do want to return information by modifying the caller's arguments? We must use the second kind of parameter available in C++: reference parameters. Let's look at these in more detail now.

# Reference Parameters

A reference parameter is one that you declare by attaching an ampersand to the name of its data type. It is called a reference parameter because the called function can refer to the corresponding argument directly. Specifically, the function is allowed to inspect and modify the caller's argument.

When a function is invoked using a reference parameter, it is the location (memory address) of the argument—not its value—that is passed to the function. Only one copy of the information exists, and it is used by both the caller and the called function. When a function is called, the argument and the parameter become synonyms for the same location in memory. When a function returns control to its caller, the link between the argument and the parameter is broken. They are synonymous only during a particular call to the function. The only evidence that a matchup between the two ever occurred is that the contents of the argument may have changed (see FIGURE 8.3).

When flow of control is in the main function, temperature can be accessed as shown by the arrow.

![](bbox=[0.03, 0.63, 0.85, 0.75])

When flow of control is in function GetTemp, every reference to temp accesses the variable temperature.

![](bbox=[0.03, 0.83, 0.85, 0.93])

FIGURE 8.3 Using a Reference Parameter to Access an Argument