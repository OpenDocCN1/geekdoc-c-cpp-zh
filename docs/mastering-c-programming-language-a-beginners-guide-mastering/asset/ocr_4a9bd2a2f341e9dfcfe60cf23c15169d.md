**Output:**
Printing int: 4
Printing float: 400.223
Printing character: Hello

# Overloading Operators

In C++, you may redefine or overload most of the built-in operators. As a result, a programmer may also utilize operators with user-defined types.

Overloaded operators are functions with unique names, consisting of the keyword "operator" followed by the symbol for the operator to be defined. An overloaded operator, like any other function, has a return type and an argument list.

# Syntax:

```
box operator+(const box&);
```

defines the addition operator, which may be used to combine two Box instances and yields the resultant Box object The majority of overloaded operators may be classified as non-member functions or class member functions. If we create the above function as a non-member function of a class, we must provide two arguments for each operand, as shown below:

# Syntax:

```
box operator+(const box&, const box&);
```

The following example uses a member function to demonstrate the idea of operator overloading. The object that