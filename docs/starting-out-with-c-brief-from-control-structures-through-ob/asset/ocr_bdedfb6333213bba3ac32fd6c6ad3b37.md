+   13.15 A member function that is never declared with a return data type and can never have arguments is
+   A) The constructor
+   B) The destructor
+   C) Both the constructor and the destructor
+   D) Neither the constructor nor the destructor

+   13.16 Destructor function names always start with
+   A) A number
+   B) Tilde character (~)
+   C) A data type name
+   D) None of the above

+   13.17 A constructor that requires no arguments is called
+   A) A default constructor
+   B) An overloaded constructor
+   C) A null constructor
+   D) None of the above

13.18 TRUE or FALSE: Constructors are never declared with a return data type.

13.19 TRUE or FALSE: Destructors are never declared with a return type.

13.20 TRUE or FALSE: Destructors may take any number of arguments.

# 13.10 Overloading Constructors

> CONCEPT: A class can have more than one constructor.

Recall from Chapter 6 that when two or more functions share the same name, the function is said to be overloaded. Multiple functions with the same name may exist in a C++ program, as long as their parameter lists are different.

A class's member functions may be overloaded, including the constructor. One constructor might take an integer argument, for example, while another constructor takes a double. There could even be a third constructor taking two integers. As long as each constructor takes a different list of parameters, the compiler can tell them apart. For example, the string class, which was introduced in Chapter 10, has several overloaded constructors. The following statement creates a string object with no arguments passed to the constructor:

```
string str;
```

This executes the string class's default constructor, which stores an empty string in the object. Another way to create a string object is to pass a string literal as an argument to the constructor, as shown here:

```
string str("Hello");
```

This executes an overloaded constructor, which stores the string “Hello” in the object.