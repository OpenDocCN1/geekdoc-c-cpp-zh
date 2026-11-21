# ## How to overload operators

The ProductList class in figure 13-2 uses overloaded operators. Specifically, this class overloads the += and = operators so you can add products to and remove products from the product list using these operators rather than the Add and Remove methods. The following topics explain how you implement overloaded operators like these.

# ## An introduction to operator overloading

Figure 13-7 presents some basic information about operator overloading. First, you should know that you can overload both unary and binary operators. The most common operators you can overload are listed in this figure.

C++ defines the meanings of these operators for built-in types such as double, int, and DateTime. However, for user-defined types such as the Product class presented in the last chapter or the ProductList class presented in this chapter, these operators are either undefined or are defined in ways that may not be appropriate for the class. For example, the + operator isn’t defined for user-defined types, but the == operator is. By default, if you compare two object variables using the == operator, they’re considered equal if they refer to the same object.

With operator overloading, you can create your own implementations of C++ operators that are appropriate for your classes. For example, a more appropriate definition of the == operator for the Product class would be to consider two Product variables equal if they refer to objects with the same values for the Code, Description, and Price properties.

As the syntax at the top of this figure shows, you use the operator keyword to declare an operator. In the operator declaration, you specify the return type, which indicates the type of object that’s returned by the operation. In most cases, the return type is the same as the class that contains the declaration (for example, Product in the Product class). Then, you specify the operator you want to define, followed by an empty parameter list for a unary operator or a parameter list with a single parameter for a binary operator.

To understand how this works, you need to realize that the first operand that’s used with a binary operator (the left operand) and the only operand that’s used with a unary operator must be an object with the same type as the class that implements the operator. In the next figure, for example, you’ll see how to overload the + operator in the ProductList class. Then, when you use this operator, the left operand must always be a ProductList object. As a result, you only need to specify the right operand when you overload the operator.