# GENERAL SYNTAX TO OVERLOAD THE BINARY (ARITHMETIC OR RELATIONAL) OPERATORS AS NONMEMBER FUNCTIONS

This section describes the general form of the functions to overload the binary operators as nonmember functions of a class.

# Function Prototype (to be included in the definition of the class):

```
friend returnType operator#(const className&,
const className&);
```

in which # stands for the binary operator to be overloaded; returnType is the type of value returned by the function; and className is the name of the class for which the operator is being overloaded.

# Function Definition:

```
returnType operator#(const className& firstObject,
const className& secondObject)
{
//algorithm to perform the operation
return value;
}
```

# EXAMPLE 13-6

This example illustrates how to overload the operators + and == as nonmember functions of the class rectangleType.

To include the operator function operator+ as a nonmember function of the class rectangleType, its prototype in the definition of rectangleType is:

```
friend rectangleType operator+(const rectangleType&,
const rectangleType&);
```

The definition of the function operator+ is as follows:

```
rectangleType operator+(const rectangleType& firstRect,
const rectangleType& secondRect)
{
rectangleType tempRect;
tempRect.length = firstRect.length + secondRect.length;
tempRect.width = firstRect.width + secondRect.width;
return tempRect;
}
```