
![](img/ddddba3d039d43c8e99a6f6b423dd855_67_0.png)

## Basic Math

## In a Nutshell

- Arithmetic in C# is very similar to virtually every other programming language out there.
- Addition: **a = 3 + 4**;
- Subtraction: **b = 7 - 2**;
- Multiplication: **c = 4 * 3**;
- Division: **d = 21 / 7**;
- The remainder operator ('%') gets the remainder of a division operation like this: **e = 22 % 7**; In this case, the variable **e** will contain the value 1.
- You can combine multiple operations into one, and use other variables too: **f = 3 * b - 4**;
- Operator precedence (order of operations) and operator associativity are rules that govern which operations happen before others in an expression that contains multiple operations. These rules can be overridden by grouping things in parentheses.
- Compound assignment operators (+=, -=, /=, *=, and %=) do the desired operation and assign it to the variable on the left. So for instance **a += 3**; is the same as **a = a + 3**;
- Chapter 9 covers additional math stuff.

With a basic understanding of variables behind us, we're ready to get into some deeper material: math. This math is all pretty easy. The basic arithmetic you learned in elementary school. Computers love math. In fact, it is basically all they can do. (Well, that and push bytes around.) But they do it incredibly fast.

In this chapter, we'll cover how to do basic arithmetic in C#. We'll start with addition and subtraction, move up through multiplication and division, a lesser known operator called the remainder operator, positive and negative numbers, operator precedence and associativity, and conclude with some compound assignment operators, which do math and assign a value all at once.

## Operations and Operators

Let's start with a quick introduction to operations and operators. Whether you know it or not, you've been working with operations since you first learned how to add. In math, an operation is a calculation that takes two (usually) numbers and does something with them to get a result. Addition is an example of an operation, as is multiplication. Operations usually have two pieces to them: an operator (like the ‘+’ sign) and operands. *Operand* is just a fancy name for the thing that the operator works on. So if we look at the operation 2 + 3, the numbers 2 and 3 are operands.

Interestingly, not all operators require two operands. Those that do are called *binary operators*. These are probably the ones you are most familiar with. We’ll also see some that only need one operand. These are called *unary operators*. C# also has an operator that requires three operands. It’s a *ternary operator*. Because of what it does, it won’t make sense to discuss it yet. We’ll look at it in Chapter 10.

## Addition, Subtraction, Multiplication, and Division

Doing the basic operations of addition, subtraction, multiplication, and division is pretty straightforward. Let’s start with a simple math problem. The following code adds the numbers 3 and 4 and stores it into the variable called *a*:

```csharp
int a = 3 + 4;
```

The same thing works for subtraction:

```csharp
int b = 5 - 2;
```

While both of the above examples show doing math on the same line as a variable declaration (which is why we see the variable’s *type* listed), all of these operations that we’ll look at can be done anywhere, not just when a variable is first declared. So this would work too:

```csharp
int a;       // Declaring the variable a.
a = 9 - 2;  // Assigning a value to a, using some math.
a = 3 + 3;  // Another assignment.

int b = 3 + 1; // Declaring b and assigning a value to b all at once.
b = 1 + 2;   // Assigning a second value to b.
```

Remember that a variable must be declared before you can use it, as shown in the above code. You can also use any previously existing variables in your math. You don’t just have to use numbers:

```csharp
int a = 1;
int b = a + 4;
int c = a - b;
```

Don't rush through the last part too quickly. The fact that you can use variables on the right hand side of an equation is how you’ll be able to calculate one thing based on another, step-by-step. As your program is running, the computer will figure out the result of the calculation on the right side of the equals sign and stick that value in the variable on the left.

You can also chain many operations together on one line:

```csharp
int result = 1 + 2 - 3 + 4 - 5 + a - b + c - d;
```

Multiplication and division work in the exact same way, though there’s a few tricks we need to watch out for if we do division with integers. We’ll look at that more in Chapter 9, but for now, we’ll just use the *float* or *double* type for division instead of integers. The sign for multiplication in C# is the asterisk (*) and the sign for division in C# is the forward slash (/).

```csharp
float totalCost = 22.54f;
float tipPercent = 0.18f;                  // Remember, this is the same as 18%
float tipAmount = totalCost * tipPercent;
```

## Chapter 7 Basic Math

```csharp
double moneyMadeFromGame = 100000;
double totalProgrammers = 4;
double moneyPerPerson = moneyMadeFromGame / totalProgrammers; // We're rich!
```

Below is a more complicated example that calculates the area of a circle based on its radius.

```csharp
// The formula for the area of a circle is pi * r ^ 2
float radius = 4;
float pi = 3.1415926536f; // The 'f' makes it a float literal instead of a double literal.
float area = pi * radius * radius;

// Using the + operator with strings results in "concatenation".
Console.WriteLine("The area of the circle is " + area + ".");
```

In the above code, we have variables for the radius of a circle, the value of the number π, and the area, which we calculate using a standard formula from geometry class. We then display the results.

Notice that we can use the `+` operator with strings (text) and numbers. This is a cool feature of C#. It knows that you can't technically add a string and a number in a mathematical sense, but there is an intelligent way of handling it. It knows that it can turn the number into a string (the text representation of the number) and then it knows of a way to add or combine strings together: concatenation. It sticks one piece of text at the end of the other to create a new one. If you run this code, you will see that the program outputs, "The area of the circle is 50.26548."

By the way, back in Chapter 3, we defined what a statement was. At this point, it is worth defining another related term: *expression*. An expression is something that evaluates to a single value. Something like `3 + 4` is an expression, because it can get turned into the value 7. `(3 * 2 - 17 + 8 / 4.0)` is also an expression. It's quite a bit more complex, but it can still be evaluated to a single value. You'll see as we go through this book that expressions and statements can get very large.

> **Try It Out!**
> **Area of a Triangle**. Following the example above for calculating the area of a circle, create your own program that calculates the area of a triangle. The formula for this is:
> $A = \frac{1}{2}bh$
> 
> A is the area of the triangle, *b* is the base of the triangle, and *h* is the height of the triangle.
> 
> You will want to create a variable in your program for each variable in the equation. Print out your results. Run through a few different values for *b* and *h* to make sure that it is working. For instance, check to make sure that if *b* is 5 and *h* is 6, the result is 15, and that if *b* is 1.5 and *h* is 4, you get 3.

## The Remainder Operator

Do you remember in elementary school, not too long after you first learned division, how you always did things like: "23 divided by 7 is 3 remainder 2"? Well in programming, calculating the remainder has its own operator. This operator is called the *remainder operator*, though it is sometimes called the *modulo operator*, or *mod* for short. This operator *only* gives you back the remainder, not the division result.

The sign for this operator is the percent sign (‘%’). So it is important to remember that in C#, ‘%’ does not mean “percent,” it means “get the remainder of.”
