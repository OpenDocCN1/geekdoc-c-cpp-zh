
## The Trouble with Fractions on Computers

Are you curious about why computers have an inherent inaccuracy when it comes to fractions? This section explains a bit more about this problem. Don't worry if you don't understand everything that is covered.

Consider however, given enough digits, any whole number can be stored exactly on a calculator. However, many fractions such as ¼ cannot be represented exactly in decimal digits. For example, on a calculator, 1 ÷ 3 produces something like

![](img/d1536b76dc9068b304a24b0563beff53_92_0.png)

This inaccuracy results because of the limitations of the decimal (also known as “base-10”) number system, which is based upon powers of 10.

Given enough digits to the left of the decimal point, any whole number can be represented exactly in decimal as some combination of quantities of powers of 10: ones (10⁰), tens (10¹), hundreds (10²), thousands (10³), and so on.

![](img/d1536b76dc9068b304a24b0563beff53_92_1.png)

Because 10 is the base, any digit can count from 0 up to 9 before carrying to the next digit to the left. For example, fourteen is written as 14, because it is a combination of a 10 and four 1s.

![](img/d1536b76dc9068b304a24b0563beff53_92_2.png)

However, to the right of the decimal point, fractions must be represented in decimal by combining quantities of negative powers of 10. In other words, we must be able to combine quantities of tenths (10⁻¹), hundredths (10⁻²), thousandths (10⁻³), and so on, in such a way that this combination equals a fraction.

![](img/d1536b76dc9068b304a24b0563beff53_92_3.png)

For example, the following quantities of these decimal fractions combine to equal ¼:

![](img/d1536b76dc9068b304a24b0563beff53_93_0.png)

However, there is simply no way to combine quantities of these decimal fractions in a way that is ever exactly equal to one-third:

![](img/d1536b76dc9068b304a24b0563beff53_93_1.png)

Rather, the result is a repeating decimal digit, which is sometimes written as

![](img/d1536b76dc9068b304a24b0563beff53_93_2.png)

Internally, computers do not use the decimal (base-10) number system to represent numbers. Rather, computers use binary (also known as “base-2”) representation, where only powers of 2 are used to represent the digits of a number. Because 2 is the base, any binary digit can count only from 0 up to 1 before carrying to the next binary digit to the left. Thus, a binary digit can only ever be a 0 or a 1. A binary digit is also known as a bit.

Why are binary numbers used to build computers? It is easier to represent a binary digit on a computer, because a device with only two possible states is all that is needed. Consider an on-off switch: the “on” position can represent a 1 in a binary digit, and the “off” position can represent a 0 in a binary digit. * Thus, computers are built using a variety of two-state devices such as transistors (which are used in computers as very fast on-off switches).

Given enough digits to the left of the binary point, any whole number can be exactly represented in binary as some combination of positive powers of 2: ones (2⁰), twos (2¹), fours (2²), eights (2³), and so on.

![](img/d1536b76dc9068b304a24b0563beff53_93_3.png)

For example, the number 14 would be written in binary as 1110, because it is a combination of an 8, a 4, and a 2:

![](img/d1536b76dc9068b304a24b0563beff53_93_4.png)

With eight binary digits, we can represent 256 different values, because we can count from 00000000 up to 11111111, the number we write in decimal as 255:

![](img/d1536b76dc9068b304a24b0563beff53_94_0.png)

This is why the RGB values we use are from 0 to 255: because 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255. Behind the scenes, Processing actually uses an eight-digit binary number (in other words, 1 byte) to store each of the three RGB components—eight binary digits for red, eight binary digits for green, and eight binary digits for blue.* An eight-digit binary number is also known as a **byte**.

However, what about binary fractions? Using digits to the right of the binary point, binary fractions must be represented as a combination of quantities of negative powers of 2. In other words, we must be able to combine quantities of halves (2⁻¹), fourths (2⁻²), eighths (2⁻³), sixteenths (2⁻⁴), thirty-seconds (2⁻⁵), and so on, in such a way that equals a given fraction.

![](img/d1536b76dc9068b304a24b0563beff53_94_1.png)

This means that, only fractions that can be represented *exactly* as binary digits are ½s, ¼s, ⅛s, 1/16s, and so on, along with any fractions that are combinations of these. For example, ⅝ is written in binary digits as 0.11 because it is equal to ½ + ¼:

![](img/d1536b76dc9068b304a24b0563beff53_94_2.png)

However, the overwhelming majority of fractions *cannot* be represented as combinations of these binary fractions. Thus, the problem of inaccuracy in representing *binary* fractions is much worse than the problem of representing decimal fractions accurately. For example, such a basic fraction as 1/10 cannot be stored exactly in binary:

0.0001100110011001100110011001100110011001100110011010...

Rather, the result is a repeating binary fraction:

![](img/d1536b76dc9068b304a24b0563beff53_94_3.png)

It's okay if you don't fully understand how the binary representation of fractions works. However, do remember this: *very few fractions* can be stored exactly as binary digits and, as a result, computers have an inherent inaccuracy when fractions are involved!

## Evaluating Expressions

When we combine two or more operands and one or more arithmetic operators, we produce what is known as an arithmetic **expression**.

### Examples

```
5 * 2
5 * 2 * 3
10.1 + 4.5
8 - 5 - 2
```

Working out the result of an expression is also known as **evaluating** that expression, because it produces a single *value* as a result.

### Examples

```
5 * 2             evaluates to 10
5 * 2 * 3         evaluates to 30
10.1 + 4.5        evaluates to 14.6
8 - 5 - 2         evaluates to 1
```

As we have seen, we can use the `println()` function to test the evaluation of expressions. For example, if we enter the following

```
println(8 - 5 - 2);
```

into the Text Editor area of the Processing window and then run this one-line program, Processing will evaluate the expression and display the resulting value. Thus, in this particular case, we see the following resulting value output to the console:

```
1
```

This output confirms that the expression `8 - 5 - 2` does indeed evaluate to 1 in Processing.

## Order of Operations

In math class, you may have learned a “PEMDAS” acronym (e.g., “Please Excuse My Dear Aunt Sally”) to help you remember the order in which the operations in an arithmetic expression are performed: **Parentheses, Exponents, Division, Multiplication, Addition, Subtraction**. These rules for the order in which the arithmetic operations are performed are also known as **operator precedence**.

The order of operations (operator precedence) in Processing works in a similar way. However, one key difference is that, like many programming languages, Processing does not have a symbol that can be used for indicating an exponent.* Thus, when two or more operators are combined in a single expression, Processing performs these operations in the following order:

- 1. Parentheses
- 2. Multiplication or division
- 3. Addition or subtraction

### Examples

```
3 * 2 + 5   evaluates to 11
3 + 2 * 5   evaluates to 13
3 + (2) * 5 evaluates to 25
```

The results of each of these expressions can be verified with calls to the println() function, as in the following program:

```
println( 3 * 2 + 5 );
println( 3 + 2 * 5 );
println( (3 + 2) * 5 );
```

When we run this program, we see the following resulting values output to the console:

```
11
13
25
```

In Processing, whenever there are two operators within an expression that have the same level of precedence, these operations are performed from left to right. This left-to-right order of operations can make a difference when integer division is involved.

For example, consider the expression

```
100 * 3 / 4
```

If we test this expression using the println() function

```
println(100 * 3 / 4 );
```

we see from the console output that this expression evaluates to

```
75
```

* As we'll learn later, Processing provides the pow() function for the purpose of raising a number to a power. For example, 3^2 would be coded as pow(3, 2).
