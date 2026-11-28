# **SPECIAL NUMBER VALUES**

Each of the 11 numeric types—eight integer types and three floating-point types—defines a handful of special values you may find useful.

All 11 define a **MinValue** and a **MaxValue**, which is the minimum and maximum value they can correctly represent. These are essentially defined as variables (technically properties, which we’ll learn more about in Level 20) that you get to through the type name. For example:

```
int aBigNumber = int.MaxValue;
short aBigNegativeNumber = short.MinValue;
```

These things are a little different from the methods we have seen in the past. They are more like variables than methods, and you don’t use parentheses to use them.

The **double** and **float** types (but not **decimal**) also define a value for positive and negative infinity called **PositiveInfinity** and **NegativeInfinity**:

```
double infinity = double.PositiveInfinity;
```

Many computers will use the **∞** symbol to represent a numeric value of infinity. This is the symbol used for infinity in the math world. Awkwardly, some computers (depending on operating system and configuration) may use the digit **8** to represent infinity in the console window. That can be confusing if you are not expecting it. You can tweak settings to get the computer to do better.

**double** and **float** also define a weird value called **NaN**, or “not a number.” NaN is used when a computation results in an impossible value, such as division by zero. You can refer to it as shown in the code below:

```
double notAnyRealNumber = double.NaN;
```

# **INTEGER DIVISION VS. FLOATING-POINT DIVISION**

Try running this program and see if the displayed result is what you expected:

```
int a = 5;
int b = 2;
int result = a / b;
Console.WriteLine(result);
```

On a computer, there are two approaches to division. Mathematically, 5/2 is 2.5. If **a**, **b**, and **result** were all floating-point types, that’s what would have happened. This division style is called *floating-point division* because it is what you get with floating-point types.

The other option is *integer division*. When you divide with any of the integer types, fractional bits of the result are dropped. This is different from *rounding*; even 9/10, which mathematically is 0.9, becomes a simple 0. The code above uses only integers, and so it uses integer division. 5/2 becomes **2** instead of **2.5**, which is placed into **result**.

This does take a little getting used to, and it will catch you by surprise from time to time. If you want integer division, use integers. If you want floating-point division, use floating-point types. Both have their uses. Just make sure you know which one you need and which one you’ve got.