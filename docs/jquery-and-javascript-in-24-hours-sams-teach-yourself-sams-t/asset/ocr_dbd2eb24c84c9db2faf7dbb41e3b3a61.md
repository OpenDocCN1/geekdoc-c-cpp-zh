```
Deleting Data object with value: 9
Deleting Data object with value: 5
Deleting Data object with value: 3
Deleting 12-year-old robot.
Deleting 6-year-old robot.
Deleting 2-year-old robot.
```

This code is much like the previous example, but this time we pass the `LinkedList` objects by reference to their respective functions for processing.

A pointer to a `Robot` object is created on line 203. After the robot's age is input by the user on line 208, a new `Robot` object is created and its address is assigned to the pointer.

The linked list's `insert()` member function is called with the `Robot` pointer, causing the object referenced by that pointer to be inserted in the list.

The same process is followed in lines 219-229, but this time to add a `Data` object to the list.

This is a powerful feature of the C++ language. After the lists are instantiated, they can be treated as fully defined types, passed into functions, and returned as values.

# Summary

C++ is a popular language to use when creating programming languages. As you are introduced to features such as templates, the reason becomes clear. C++ exposes the building blocks of the language to modification.

Templates enable the functionality of a class to be adapted to more than one data type without repeating code for each type.

With templates, code can be written in the abstract that applies to multiple types of data.

# Q&A

Q. Why use templates when macros will do?
A. Templates are type-safe and built in to the language. The compiler can do a lot more with templates to ensure they are used correctly, making the resulting program less likely to contain errors.

Q. What is the difference between the parameterized type of a template function and the parameters to a normal function?
A. A regular function (non-template) takes parameters on which it may take action. A template function allows you to parameterize the type of a particular parameter to the function.