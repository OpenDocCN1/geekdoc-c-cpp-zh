
## Declaring Increment and Decrement Operators

C# allows you to declare your own version of the increment (++) and decrement (--) operators. The usual rules apply when declaring these operators: they must be public, they must be static, and they must be unary (they can only take a single parameter). Here is the increment operator for the Hour structure:

```csharp
struct Hour
{
    ...
    public static Hour operator ++(Hour arg)
    {
        arg.value++;
        return arg;
    }
    ...
    private int value;
}
```

The increment and decrement operators are unique in that they can be used in prefix and postfix forms. C# cleverly uses the same operator for both the prefix and postfix versions. The result of a postfix expression is the value of the operator before the expression takes place. In other words, the compiler effectively converts the code

```csharp
Hour now = new Hour(9);
Hour postfix = now++;
```

to this:

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator ++(now); // pseudocode, not valid C#
```

The result of a prefix expression is the return value of the operator. The C# compiler effectively converts the code

```csharp
Hour now = new Hour(9);
Hour prefix = ++now;
```

to this:

```csharp
Hour now = new Hour(9);
Hour prefix = Hour.operator ++(now); // pseudocode, not valid C#
```

This equivalence means that the return type of the increment and decrement operators must be the same as the parameter type.

### Comparing Operators in Structures and Classes

Be aware that the implementation of the increment operator in the `Hour` structure works only because `Hour` is a structure. If you change `Hour` into a class but leave the implementation of its increment operator unchanged, you will find that the postfix translation won't give the correct answer. If you remember that a class is a reference type and revisit the compiler translations explained earlier, you can see why this occurs:

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator++(now); // pseudocode, not valid C#
```

If `Hour` is a class, the assignment statement `postfix = now` makes the variable `postfix` refer to the same object as `now`. Updating `now` automatically updates `postfix`. If `Hour` is a structure, the assignment statement makes a copy of `now` in `postfix`, and any changes to `now` leave `postfix` unchanged, which is what we want.

The correct implementation of the increment operator when `Hour` is a class is as follows:

```csharp
class Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator ++(Hour arg)
    {
        return new Hour(arg.value + 1);
    }
    ...
    private int value;
}
```

Notice that `operator ++` now creates a new object based on the data in the original. The data in the new object is incremented, but the data in the original is left unchanged. Although this works, the compiler translation of the increment operator results in a new object being created each time it is used. This can be expensive in terms of memory use and garbage collection overhead. Therefore, it is recommended that you limit operator overloads when you define types. This recommendation applies to all operators, and not just to the increment operator.

### Defining Operator Pairs

Some operators naturally come in pairs. For example, if you can compare two `Hour` values by using the `!=` operator, you would expect to be able to also compare two `Hour` values by using the `==` operator. The C# compiler enforces this very reasonable expectation by insisting that if you define either `operator ==` or `operator !=`, you must define them both. This neither-or-both rule also applies to the < and > operators and the <= and >= operators. The C# compiler does not write any of these operator partners for you. You must write them all explicitly yourself, regardless of how obvious they might seem. Here are the == and != operators for the Hour structure:

```csharp
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    ...

    public static bool operator ==(Hour lhs, Hour rhs)
    {
        return lhs.value == rhs.value;
    }

    public static bool operator !=(Hour lhs, Hour rhs)
    {
        return lhs.value != rhs.value;
    }

    ...

    private int value;
}
```

The return type from these operators does not actually have to be Boolean. However, you would have to have a very good reason for using some other type, or these operators could become very confusing!

> **Note** If you define operator == and operator != in a class, you should also override the Equals and GetHashCode methods inherited from System.Object or System.ValueType if you are creating a structure. The Equals method should exhibit exactly the same behavior as operator ==. (You should define one in terms of the other.) The GetHashCode method is used by other classes in the Microsoft .NET Framework. (When you use an object as a key in a hash table, for example, the GetHashCode method is called on the object to help calculate a hash value. For more information, see the .NET Framework Reference documentation supplied with Visual Studio 2010.) All this method needs to do is return a distinguishing integer value. (Don't return the same integer from the GetHashCode method of all your objects, however, because this will nullify the effectiveness of the hashing algorithms.)

## Implementing Operators

In the following exercise, you will develop a class that simulates complex numbers.

A complex number has two elements: a real component and an imaginary component. Typically, a complex number is represented in the form (x + yi), where x is the real component and yi is the imaginary component. The values of x and y are regular integers, and i represents the square root of –1 (hence the reason why yi is imaginary). Despite their rather obscure and theoretical feel, complex numbers have a large number of uses in the fields of electronics, applied mathematics, physics, and many aspects of engineering.

> Note The .NET Framework 4.0 now includes a type called Complex in the System.Numerics namespace that implements complex numbers, so there is no real need to define your own implementation any more. However, it is still instructive to see how to implement some of the common operators for this type.

You will implement complex numbers as a pair of integers that represent the coefficients x and y for the real and imaginary elements. You will also implement the operands necessary for performing simple arithmetic using complex numbers. The following table summarizes how to perform the four primary arithmetic operations on a pair of complex numbers, (a + bi) and (c + di).

| Operation | Calculation |
|---|---|
| (a + bi) + (c + di) | ((a + c) + (b + d)i) |
| (a + bi) – (c + di) | ((a – c) + (b – d)i) |
| (a + bi) * (c + di) | ((a * c – b * d) + (b * c + a * d)i) |
| (a + bi) / (c + di) | (((a * c + b * d) / (c * c + d * d)) + (b * c – a * d) / (c * c + d * d))i) |

### Create the Complex class, and implement the arithmetic operators

- 1. Start Microsoft Visual Studio 2010 if it is not already running.
- 2. Open the ComplexNumbers project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter21\ComplexNumbers folder in your Documents folder. This is a console application that you will use to build and test your code. The Program.cs file contains the familiar DoWork method.
- 3. On the Project menu, click Add Class. In the Add New Item – Complex Numbers dialog box, type Complex.cs in the Name text box and then click Add. Visual Studio creates the Complex class and opens the Complex.cs file in the Code and Text Editor window.
- 4. Add the automatic integer properties Real and Imaginary to the Complex class, as shown next in bold. You will use these two properties to hold the real and imaginary components of a complex number.

```csharp
class Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }
}
```
