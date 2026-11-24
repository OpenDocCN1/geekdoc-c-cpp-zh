
```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 15. Build the solution and correct any errors.

## Task 3: Test the ControlRegister class by using the test harness

- 1. Start the Exercise2TestHarness application.

- 2. Verify that the output from the console appears correctly. The output should resemble the following code example.

```
RegisterData : 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData : 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 0 to 1

RegisterData : 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. Close the Exercise2TestHarness window.

- 4. Close Visual Studio.

## Lab Review

- Can you overload an indexer in a child class?
- What are some of the advantages of using an indexer in your class?
- When can it be inappropriate to use an indexer in your class?

## Review Questions

- 1. Can you overload an indexer in a child class?
- 2. What are some of the advantages of using an indexer in your class?
- 3. When can it be inappropriate to use an indexer in your class?

## Lesson 3

### Overloading Operators

- What Is Operator Overloading?
- Overloading an Operator
- Restrictions When Overloading Operators
- Best Practices When Overloading Operators
- Implementing and Using Conversion Operators
- Demonstration: Overloading an Operator

Many of the built-in types defined by Visual C# provide operators to enable you to perform some common operations on them. For example, Visual C# defines operators such as +, -, *, and /, which have a well-defined behavior over numeric data. However, you have also seen that the + operator can work on the string type, when its behavior is quite different; the + operator for strings concatenates strings together. This is an example of an overloaded operator.

You can implement overloaded operators for your own types. This lesson shows you how to define and implement operator overloading. It also describes some best practices you should follow when you define operators for your types.

## Objectives

After completing this lesson, you will be able to:

- Describe how operator overloading works.
- Define an overloaded operator.
- Explain the restrictions when overloading operators.
- Explain the best practices for operator overloading.
- Describe how to implement and use conversion operators.

## What Is Operator Overloading?

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_67_0.png)

## Key Points

Visual C# includes several operators that enable you to perform common operations on objects. You can use these operators to construct expressions. The exact behavior of each of the operators is dependent on the type of the object that you perform the operation on.

An operator is a special method that takes a set of parameters and returns a value. When you invoke an operator, the operands are passed as parameters to this method, and the value returned by the method is used as the result of the operator. When you overload an operator, you provide your own implementation of this method.

Visual C# defines three categories of operators that you can overload:

- Unary operators. These operators include !, ++, --, + and –. When you overload these operators, you specify a single parameter that must be of the same type as the class that defines the operator.

- Binary operators. These operators include *, /, +, -, and %. When you overload these operators, you specify two parameters, at least one of which must be of the same type as the class that defines the operator.

- Conversion operators. You can use these operators to change data from one type to another. When you overload these operators, you specify a single parameter that contains the data that you want to convert from. This data can be any valid type.

You cannot overload all of the operators defined by Visual C#. The following table summarizes which operators you can and cannot overload.

| Operators | Ability to be overloaded |
| :--- | :--- |
| +, -, !, ~, ++, --, true, false | These unary operators can be overloaded. |
| +, -, *, /, %, &, \|, ^, <<, >> | These binary operators can be overloaded. |
| ==, !=, <, >, <=, >= | These comparison operators can be overloaded. |
| &&, \|\| | The conditional logical operators cannot be overloaded, but they are evaluated using & and \|, which can be overloaded. |
| [] | The array indexing operator cannot be overloaded, but you can define indexers. |
| () | The cast operator cannot be overloaded, but you can define new conversion operators as described later in this module. |
| +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= | Assignment operators cannot be overloaded, but +=, for example, is evaluated by using +, which can be overloaded. |
| =, ., ?:, ->, new, is, sizeof, typeof | These operators cannot be overloaded. |

Question: If you overload the + operator in a type, does the compiler automatically generate an equivalent - operator?

## Overloading an Operator

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_69_0.png)

## Key Points

To define your own operator behavior, you must overload a selected operator. You use method-like syntax with a return type and parameters, but the name of the method is the keyword operator together with the symbol for the operator that you are overloading. For example, to overload the + operator, you define a method called operator +.

For example, the following code example shows a user-defined structure named Hour that defines a binary + operator to add together two instances of Hour.

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    ...
    private int value;
}
```

Notice the following points about the operator + method:

- All operators must be public.
- All operators must be static. Operators are never polymorphic and cannot use the virtual, abstract, override, or sealed modifier.

Tip: When declaring highly stylized functionality (such as operators), it is useful to adopt a naming convention for the parameters. For example, developers often use lhs and rhs (acronyms for left-hand side and right-hand side, respectively) for binary operators.

When you use the + operator on two expressions of type Hour, the Visual C# compiler automatically converts your code to a call to your operator + method. Take the following code example as an example.

```
Hour Example(Hour a, Hour b)
{
    return a + b;
}
```

The Visual C# compiler converts the previous code into code that resembles the following code example (this is pseudocode and not legal Visual C# syntax).

```
Hour Example(Hour a, Hour b)
{
    return Hour.operator +(a,b); // pseudocode
}
```

There is one final rule that you must follow when declaring an operator: at least one of the parameters must always be of the containing type. In the preceding operator + method example for the Hour class, one of the parameters, a or b, must be an Hour object. In this example, both parameters are Hour objects.

Operators follow the usual overloading rules, and you can overload an operator as many times as you want in a class as long as the Visual C# compiler can distinguish between each overload (the signatures must be unique in the class). For example, you can define an additional implementation of the operator + method to add an integer (a number of hours) to an Hour object—the first
