
## The Expression Types

| Class | Description |
|---|---|
| The Expression class | Provides static methods to create other expression objects |
| The BinaryExpression class | Represents an expression with a binary operator |
| The ConstantExpression class | Represents a constant reference in an expression |
| The MemberExpression class | Represents a reference to members, such as a property in a type |
| The UnaryExpression class | Represents unary operations in expressions |
| The Expression<TDelegate> class | Represents a lambda expression |

## Key Points

Every node in an expression tree is an expression object. The System.Linq.Expressions namespace in the .NET Framework class library defines expression types that you can use to represent any valid C# expression. All of these types inherit from the Expression class in the System.Linq.Expressions namespace.

> Note: If you develop a Windows® Presentation Foundation (WPF) application, you should be aware that WPF defines an Expression type. You will need to use the Expression type from the System.Linq.Expressions namespace, so it is useful to create an alias for the namespace and use the alias to avoid ambiguity.

The following code example shows how to add an alias for the System.Linq.Expressions namespace named Expressions.

```
using Expressions = System.Linq.Expressions;
```

## Combining Expressions by Using the Expression Class

You build simple expressions by using the appropriate expression type. You can then combine these simple expressions into more complex expressions by using the Expression class. The Expression class is an abstract type that acts as the parent of all of the various expression types. The Expression class also provides a large number of static factory methods for combining expressions together into new expression trees by using any of the operators that are available in the C# language. For example, the Expression.Add factory method takes two Expression objects and generates a new expression tree that combines them by using the addition operator (+).

> Note: The following sections describe some of the commonly used expression types and the static factory methods that you use to construct them. There are many other expression types available in the System.Linq.Expressions namespace.

## The BinaryExpression Class

The BinaryExpression class represents an expression that uses a binary operator, such as +, -, >, or <, to combine child expressions. Methods such as Expression.Add, Expression.Subtract, Expression.GreaterThan, and Expression.LessThan return a BinaryExpression object. The following code example shows how to create a BinaryExpression object that adds two values.

```
// Assume that expression1 and expression2 are expression tree objects.
BinaryExpression myExp = Expression.Add(expression1, expression2);
```

## The ConstantExpression Class

You represent constant values by using the ConstantExpression class. To create a ConstantExpression object, you use the Expression.Constant static method. You must provide the value—and optionally the type as a System.Type object—as arguments to the Constant method. Note that you can use the typeof operator to return the type of a type.

The following code example shows how to define a ConstantExpression expression for the integer value 5.

```
ConstantExpression constant = Expression.Constant(5, typeof(int));
```

## The MemberExpression Class

The MemberExpression class enables you to reference a property or field of an object. For example, you can use a MemberExpression object to represent the x.member expression in the binary expression x.member > 20.

To create an instance of the MemberExpression class, you use the static MakeMemberAccess method of the Expression class. The MakeMemberAccess method takes two arguments: a reference to the object that contains the member in the form of an Expression object and a reference to the member itself in the form of a System.Reflection.MemberInfo object. The Expression object that represents the object can be a reference to a parameter that is passed to a lambda expression (this is described later in this topic) or it can be a Constant expression if you need to refer to an object that was created outside a lambda expression.

> Note: You can use reflection to create the MemberInfo object that represents a member of an object. Obtaining member references by using reflection is covered in the next topic.

The following code example shows how to create a MemberExpression object to access a property of an object called myData of type MyType.

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo class that references a field that the MyType type
// exposes.

MyType myData = ...;

MemberExpression member = Expression.MakeMemberAccess(
    Expression.Constant(myData), propertyInfo);
```

Occasionally, you may need to access a static member of a type. In this case, you can specify null instead of a reference to a specific instance of an object as the first parameter to the MakeMemberAccess method. The following code example shows how to create a MemberExpression object to access a static property.

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo object that references a static property of a type.
MemberExpression staticProperty =
    Expression.MakeMemberAccess(null, propertyInfo);
```

## The UnaryExpression Class

The UnaryExpression class represents expressions that are based on unary operations; that is, operations that act only on a single argument. An example of a unary operation is negating a value. To create a unary expression that negates a value, you use the static Negate method of the Expression class, as the following code example shows.

```
// Assume that the parameter is a valid ParameterExpression object.
Expressions.UnaryExpression negation =
Expressions.Expression.Negate(parameter);
```

You can also use the following methods to create a UnaryExpression object:

- ArrayLength. This method creates an expression that returns the length of a one-dimensional array that is provided as the parameter.
- Convert. This method creates an expression that converts the object that the first parameter specifies to the type that is specified by using a System.Type object as the second parameter.
- ConvertChecked. This method creates an expression that converts the object that the first parameter specifies to the type that is specified by using a System.Type object as the second parameter, and it performs overflow checking on the conversion.
- Negate. This method creates an expression that negates the value of an expression.
- NegateChecked. This method creates an expression that negates the value of an expression and checks for numeric overflow.
- Not. This method creates an expression that performs a bitwise NOT operation on the parameter.
- Quote. This method creates an expression that returns a constant value of the type of the parameter.
- TypeAs. This method creates an expression that performs an explicit reference or boxing conversion and returns null if the conversion fails.
- UnaryPlus. This method creates an expression that performs a unary plus operation.

## Building Lambda Expressions

Lambda expressions contain two main elements: a list of parameters and a body that can return a value that is based on a calculation that involves these parameters. For example, the following code example shows a lambda expression that takes a single parameter called x. The body of the lambda expression is a binary expression that is based on this parameter.

```
x => x > 2
```

You use the generic Expression<TDelegate> type to construct an expression tree that represents a lambda expression. The TDelegate type parameter should reference a delegate that matches the signature of the lambda expression. In this example, you can use the Func<int, int, bool>, which represents a delegate that takes a single integer parameter and returns a Boolean value.

You use the Expression.Parameter method to build an expression tree that represents a parameter to a lambda expression. This method expects the type of the parameter and a name as arguments. You can then construct a BinaryExpression object that references this parameter and performs the specified calculation. Finally, you can combine these two expression trees into a lambda expression by using the generic Expression.Lambda method, specifying the type of the delegate that the lambda expression references as the type parameter. The following code example shows how to build an expression tree for the lambda expression in the preceding code example.

```
Expression<Func<int, bool>> lambda = null;
ParameterExpression pe = Expression.Parameter(typeof(int), "x");
ConstantExpression two = Expression.Constant(2, typeof(int));
BinaryExpression body = Expression.GreaterThan(pe, two);
lambda = Expression.Lambda<Func<int, bool>>(body, pe);
Console.WriteLine(lambda.ToString());
```

The following code example shows the output that this code generates.

```
x => (x > 2)
```

Question: How would you define an expression that checks whether a member named x is equal to the constant value 24?
