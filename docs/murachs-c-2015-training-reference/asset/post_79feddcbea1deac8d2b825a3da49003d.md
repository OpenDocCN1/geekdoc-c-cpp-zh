
## How to create a delegate

### Using an anonymous method

```
ProductList.ChangeHandler myDelegate =
    delegate (ProductList products)
    {
        Console.WriteLine("The products list has changed!");
        for (int i = 0; i < products.Count; i++) { ... }
    };
myDelegate(products);
```

### Using a lambda expression

```
ProductList.ChangeHandler myDelegate = products =>
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++) { ... }
};
myDelegate(products);
```

## How to wire an event

### Using an anonymous method

```
products.Changed += delegate (ProductList products)
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++) { ... }
};
```

### Using a lambda expression

```
products.Changed += products =>
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++) { ... }
};
```

## Description

- An anonymous method is a method without a name. You can use an anonymous method when you create a delegate instead of specifying a named method. If the method is only called from one place, this can help simplify your code.
- A lambda expression is similar to an anonymous method, but it uses the lambda operator instead of the delegate keyword.
- You can also wire an anonymous method or lambda expression to an event. When you do that, you should place the code in the class constructor, or if the class is a form, the Load event handler.

## How to overload operators

The ProductList class in figure 13-2 uses overloaded operators. Specifically, this class overloads the + and – operators so you can add products to and remove products from the product list using these operators rather than the Add and Remove methods. The following topics explain how you implement overloaded operators like these.

## An introduction to operator overloading

Figure 13-8 presents some basic information about operator overloading. First, you should know that you can overload both unary and binary operators. The most common operators you can overload are listed in this figure.

C# defines the meanings of these operators for built-in types such as decimal, int, string, and DateTime. However, for user-defined types such as the Product class presented in the last chapter or the ProductList class presented in this chapter, these operators are either undefined or are defined in ways that may not be appropriate for the class. For example, the + operator isn’t defined for user-defined types, but the == operator is. By default, if you compare two object variables using the == operator, they’re considered equal if they refer to the same object.

With operator overloading, you can create your own implementations of C# operators that are appropriate for your classes. For example, a more appropriate definition of the == operator for the Product class would be to consider two Product variables equal if they refer to objects with the same Code, Description, and Price properties.

As the syntax at the top of this figure shows, you use the operator keyword to declare an operator. In the operator declaration, you specify the return type, which indicates the type of object that’s returned by the operation. In most cases, the return type is the same as the class that contains the declaration (for example, Product in the Product class). Then, you specify the operator you want to define, followed by one or two operands depending on whether the operator is a unary or a binary operator.

Notice that operators are always declared as static. That way, they can deal with null operands properly. That will make more sense when you see the code for the overloaded == operator.

Overloaded operators often depend on methods that are defined by the class. In figure 13-9, for example, you’ll see that the + operator for the ProductList class uses the Add method of the class to add a product to the list. Then, in figure 13-10, you’ll see that the == and != operators for the Product class are implemented by overriding the Equals method of the Object class, which is inherited by all other classes.

## The syntax for overloading unary operators

```
public static returnType operator unary-operator(type operand)
```

## The syntax for overloading binary operators

```
public static returnType operator
binary-operator(type-1 operand-1, type-2 operand-2)
```

## Common operators you can overload

- Unary operators
- + - ! ++ -- true false

- Binary operators
- + - * / % & | == != > < >= <=

| Method | Description |
|---|---|
| Equals(object) | Returns a Boolean value that indicates whether the current object refers to the same instance as the specified object. If that's not what you want, you can override this method as shown in figure 13-10. |
| Equals(object1, object2) | A static version of the Equals method that compares two objects to determine if they refer to the same instance. |

| Method | Description |
|---|---|
| GetHashCode() | Returns an integer value that's used to identify objects in a hash table. If you override the Equals method, you must also override the GetHashCode method. |

## Description

- You use the `operator` keyword to *overload an operator* within a class. For example, you might overload the + operator in the ProductList class so it can be used to add products to the list. You might also overload the == and != operators in the Product class so you can compare two Product objects to see if they contain identical data rather than whether they refer to the same instance.
- You can overload all of the unary and binary operators shown above, as well as some that aren't presented in this book. When you overload a binary operator, *operand-1* is the operand that appears to the left of the operator, and *operand-2* is the operand that appears to the right of the operator.
- *Overloaded operators* are always static so they can deal with null operands properly.
- When you overload relational operators like == and !=, you need to provide your own versions of the Equals and GetHashCode methods. See figure 13-10 for details.

## How to overload arithmetic operators

Figure 13-9 shows how to overload arithmetic operators such as + and -. For instance, the code at the top of this figure shows an implementation of the + operator for the ProductList class. This operator is used to add a Product object to the product list. As you can see, the declaration for the + operator specifies ProductList as the return type, which means that it will return a ProductList object. In addition, this operator accepts two parameters: a ProductList object named pl and a Product object named p. Then, the code for the + operator calls the Add method of the pl operand, passing the p object as the argument. This method adds the p object to the products list that's stored in the pl object. Then, the + operator returns the pl object.

The second code example shows how you might use the + operator in an application to add a Product object to a product list. First, a new ProductList object named products is created. Then, a new Product object named p is created. Finally, the + operator is used in an assignment statement to add the product to the product list.

The third example in this figure shows another way that you can use the overloaded + operator of the ProductList class to add a Product object to a product list. As you can see, this statement uses the += shortcut assignment operator. You may remember from chapter 4 that you can use shortcut operators like these in place of the assignment operator when the expression that's being assigned involves an arithmetic operation. You can use these shortcut operators with overloaded operators as well. Note that you don't need to provide any special code to use a shortcut operator. That's because when you use a shortcut operator, the compiler automatically converts it to an equivalent assignment statement that uses the assignment operator (=) and an arithmetic operator.

As you learned earlier in this chapter, C# also uses the += operator to wire event handlers to events. However, this is not an example of overloading operators. Instead, the use of the += operator for wiring events is a language feature that's built in to the C# compiler.

If an operator simply returns an expression or executes a single statement, you can code it as an expression-bodied operator. This is illustrated by the last example in this figure. Here, declaration for the + operator of the ProductList class is followed by the lambda operator and the statement that calls the Add method to add the product that's passed to the second parameter to the product list that's passed to the first parameter. Notice that for this to work, the Add method had to be changed so it returned the new product list to the + operator.
