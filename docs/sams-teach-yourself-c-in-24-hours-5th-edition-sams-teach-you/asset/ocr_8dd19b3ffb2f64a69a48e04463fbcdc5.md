```
Deleting Data object with value: 9
Deleting Data object with value: 5
Deleting Data object with value: 3
Deleting Data object with value: 1
Deleting 14 year old Cat.
Deleting 12 year old Cat.
Deleting 9 year old Cat.
Deleting 5 year old Cat.
Deleting 3 year old Cat.
```

This code is much like the previous example, but this time we pass the LinkedList objects by reference to their respective functions for processing.

A pointer to a Cat object is created on line 203. After the cat's age is input by the user on line 208, a new Cat object is created and its address is assigned to the pointer.

The linked list's insert() member function is called with the Cat pointer, causing the object referenced by that pointer to be inserted in the list.

The same process is followed in lines 219-230, but this time to add a Data object to the list.

This is a powerful feature. After the lists are instantiated, they can be treated as fully defined types, passed into functions, and returned as values.

# Summary

C++ is a popular language to use when creating programming languages. As you are introduced to features such as templates, the reason becomes clear. C++ exposes the building blocks of the language to modification.

Templates enable the functionality of a class to be adapted to more than one data type without repeating code for each type.

With templates, code can be written in the abstract that applies to multiple types of data.

# Q&A

Q. Why use templates when macros will do?

A. Templates are type-safe and built in to the language.

Q. What is the difference between the parameterized type of a template function and the parameters to a normal function?