
I recommend that you skip **var** and use specific types as you start working in C#. Doing this helps you think about types more carefully. After some practice, if you want to switch to **var**, go for it.

I want to make this next point very clear, so pay attention: a variable that uses **var** still has a specific type. It isn’t a mystery type, a changeable type, or a catch-all type. It still has a specific type; we have just left it unwritten. This does not work:

```csharp
var something = "Hello";
something = 3; // ERROR. Cannot store an int in a string-typed variable.
```

## THE CONVERT CLASS AND THE PARSE METHODS

With 14 types at our disposal, we will sometimes need to convert between types. The easiest way is with the **Convert** class. The **Convert** class is like the **Console** class—a thing in the system that provides you with a set of tasks or capabilities that it can perform. The **Convert** class is for converting between these different built-in types. To illustrate:

```csharp
Console.Write("What is your favorite number?");
string favoriteNumberText = Console.ReadLine();
int favoriteNumber = Convert.ToInt32(favoriteNumberText);
Console.Write(favoriteNumber + " is a great number!");
```

You can see that **Convert**’s **ToInt32** method needs a **string** as an input and gives back or returns an **int** as a result, converting the text in the process. The **Convert** class has **ToWhatever** methods to convert among the built-in types:

| Method Name | Target Type |
|-------------|-------------|
| ToByte | byte |
| ToInt16 | short |
| ToInt32 | int |
| ToInt64 | long |
| ToChar | char |
| ToSingle | float |
| ToDecimal | decimal |
| ToSByte | sbyte |
| ToUInt16 | ushort |
| ToUInt32 | uint |
| ToUInt64 | ulong |
| ToString | string |
| ToDouble | double |
| ToBoolean | bool |

Most of the names above are straightforward, though a few deserve some explanation. The names are not a perfect match because the **Convert** class is part of .NET’s Base Class Library, which all .NET languages use. No two languages use the same name for things like **int** and **double**.

The **short**, **int**, and **long** types, use the word **Int** and the number of bits they use. For example, a **short** uses 16 bits (2 bytes), so **ToInt16** converts to a **short**. **ushort**, **uint**, and **ulong** do the same, just with **UInt**.

The other surprise is that converting to a **float** is **ToSingle** instead of **ToFloat**. But a **double** is considered “double precision,” and a **float** is “single precision,” which is where the name comes from.

All input from the console window starts as **strings**. Many of our programs will need to convert the user’s text to another type to work with it. The process of analyzing text, breaking it apart, and transforming it into other data is called parsing. The Convert class is a great starting point for parsing text, though we will also learn additional parsing tools over time.

## Parse Methods

Some C# programmers prefer an alternative to the Convert class. Many of these types have a Parse method to convert a string to the type. For example:

```csharp
int number = int.Parse("9000");
```

Some people prefer this style over the mostly equivalent Convert.ToInt32. I'll generally use the Convert class in this book. But feel free to use this second approach if you prefer it.

| Knowledge Check | Type System | 25 XP |
| :--- | :--- | :---: |

Check your knowledge with the following questions:

- True/False. The int type can store any possible integer.
- Order the following by how large their range is, from smallest to largest: short, long, int, byte.
- True/False. The byte type is signed.
- Which can store higher numbers, int or uint?
- What three types can store floating-point numbers?
- Which of the options in question 5 can hold the largest numbers?
- Which of the options in question 5 is the most precise?
- What type does the literal value "8" (including the quotes) have?
- What type stores true or false values?

Answers: (1) false. (2) byte, short, int, long. (3) false. (4) uint. (5) float, double, decimal. (6) double. (7) decimal. (8) string. (9) bool.

The following page contains a diagram that summarizes the C# type system. It includes everything we have discussed in this level and quite a few other types and categories we will discuss in the future.

## C# Types

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_0.png)

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_1.png)

Integral Type: All integer types and char
Simple Type: A value type that supports literals
CONSTANTS.

| Range | |
|---|---|
| sbyte | -128 to 127 |
| short | -32,768 to 32,767 |
| int | -2,147,483,648 to 2,147,483,647 |
| long | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| byte | 0 to 255 |
| ushort | 0 to 65,535 |
| uint | 0 to 4,294,967,295 |
| ulong | 0 to 18,446,744,073,709,551,615 |

| Floating point types | |
|---|---|
| float | 1.5 x 10e-45 to ±3.4 x 10e38 |
| double | 4.9 x 10e-324 to ±1.7 x 10e308 | 15 to 16 digits of precision |
| decimal | 1.0 x 10^-28 to ±7.9228 x 10^28 | 28 to 29 digits of precision |

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_2.png)

### Composed of other elements

### You can define your own

## Speedrun

- Addition (+), subtraction (-), multiplication (*), division (/), and remainder (%) can all be used to do math in expressions: `int a = 3 + 2 / 4 * 6;`
- The + and - operators can also be used to indicate a sign (or negate a value): +3, -2, or -a.
- The order of operations matches the math world. Multiplication and division happen before addition and subtraction, and things are evaluated left to right.
- Change the order by using parentheses to group things you want to be done first.
- Compound assignment operators (+=, -=, *=, /=, %=) are shortcuts that adjust a variable with a math operation. `a += 3;` is the same as `a = a + 3;`
- The increment and decrement operators add and subtract one: `a++; b--;`
- Each of the numeric types defines special values for their ranges (`int.MaxValue`, `double.MinValue`, etc.), and the floating-point types also define `PositiveInfinity`, `NegativeInfinity`, and `NaN`.
- Integer division drops remainders while floating-point division does not. Dividing by zero in either system is bad.
- You can convert between types by casting: `int x = (int)3.3;`
- The `Math` and `MathF` classes contain a collection of utility methods for dealing with common math operations such as `Abs` for absolute value, `Pow` and `Sqrt` for powers and square roots, and `Sin`, `Cos`, and `Tan` for the trigonometry functions sine, cosine, and tangent, and a definition of pi (`Math.PI`)

Computers were built for math, and it is high time we saw how to make the computer do some basic arithmetic.

## OPERATIONS AND OPERATORS

Let's start by defining a few terms. An operation is a calculation that takes (usually) two numbers and produces a single result by combining them somehow. Each operator indicates how the numbers are combined, and a particular symbol represents each operator. For example, 2 + 3 is an operation. The operator here is addition, shown with the + symbol. The things an operation uses—the 2 and 3 here—are called operands.

Most operators need two operands. These are called binary operators (“binary” meaning “composed of two things”). An operator that needs one operand is a unary operator, while one that needs three is a ternary operator. C# has many binary operators, a few unary operators, and a single ternary operator.

## ADDITION, SUBTRACTION, MULTIPLICATION, AND DIVISION

C# borrows the operator symbols from the math world where it can. For example, to add together 2 and 3 and store its result into a variable looks like this:

```csharp
int a = 2 + 3;
```

The 2 + 3 is an operation, but all operations are also expressions. When our program runs, it will take these two values and evaluate them using the operation listed. This expression evaluates to a 5, which is the result placed in a’s memory.

The same thing works for subtraction:

```csharp
int b = 5 - 2;
```

Arithmetic like this can be used in any expression, not just when initializing a variable:

```csharp
int a;
// Declaring the variable a.
a = 9 - 2;
// Assigning a value to a, using some math.
a = 3 + 3;
// Another assignment.
```

```csharp
int b = 3 + 1;
// Declaring b and assigning a value to b all at once.
b = 1 + 2;
// Assigning a second value to b.
```

Operators do not need literal values; they can use any expression. For example, the code below uses more complex expressions that contain variables:

```csharp
int a = 1;
int b = a + 4;
int c = a - b;
```

That is important. Operators and expressions allow us to work through some process (sometimes called an algorithm) to compute a result that we care about, step by step. Variables can be updated over time as our process runs.

Multiplication uses the asterisk (*) symbol:

```csharp
float totalPies = 4;
float slicesPerPie = 8;
float totalSlices = totalPies * slicesPerPie;
```

Division uses the forward slash (/) symbol.

```csharp
double moneyMadeFromGame = 100000;
double totalProgrammers = 4;
double moneyPerPerson = moneyMadeFromGame / totalProgrammers;
```
