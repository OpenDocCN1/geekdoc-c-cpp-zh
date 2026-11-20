# Overloading Binary Operators

Suppose that # represents a binary operator (arithmetic, such as +; or relational, such as ==) that is to be overloaded for the class rectangleType. This operator can be overloaded as either a member function of the class or as a friend function. We will describe both ways to overload this operator.

# OVERLOADING THE BINARY OPERATORS AS MEMBER FUNCTIONS

Suppose that # is overloaded as a member function of the class rectangleType. The name of the function to overload # for the class rectangleType is:

```
operator#
```

Because myRectangle and yourRectangle are both objects of type rectangleType, you can perform the operation:

```
myRectangle # yourRectangle
```

The compiler translates this expression into the following expression:

```
myRectangle.operator#(yourRectangle)
```

This expression clearly shows that the function operator# has only one parameter, which is yourRectangle. The object on the left of the operator# is the object that is invoking the function operator#, and the object on the right of operator# is passed as a parameter to this function.

Because operator# is a member of the class rectangleType and myRectangle is an object of type rectangleType, in the previous statement, operator# has direct access to the private members of the object myRectangle.

# GENERAL SYNTAX TO OVERLOAD THE BINARY (ARITHMETIC OR RELATIONAL) OPERATORS AS MEMBER FUNCTIONS

This section describes the general form of the functions used to overload binary operators as member functions of a class.

# **Function Prototype (to be included in the definition of the class):**

```
returnType operator#(const className&) const;
```

in which # stands for the binary arithmetic or relational operator to be overloaded; returnType is the type of value returned by the function; and className is the name of the class for which the operator is being overloaded.