
| Addition | + |
| Subtraction | - |

The numbers that we use with these operators are known as operands. Thus, when we add 3 and 2,

```
3 + 2
```

the operation is addition, the operator is the + sign, and the operands are 3 and 2.

## int Arithmetic

Open Processing and start a new sketch by selecting File > New. Save this new sketch as Arithmetic.

![](img/d1536b76dc9068b304a24b0563beff53_87_0.png)

Processing is similar to many other programming languages in the way it performs arithmetic with integers—that is, with int values. The important principle to bear in mind regarding integer arithmetic in Processing is this:

> If—and only if—both of the operands in an arithmetic operation are of int type, then the result will also be an int value.

This is a fairly straightforward principle for multiplication, addition, and subtraction with integers. Examples:

- 5 * 7 result: 35 (not 35.0)
- 4 + 6 result: 10 (not 10.0)
- 8 - 3 result: 5 (not 5.0)

Processing's println() function displays a line of information in the console and then advances to the next line in the console. (We will learn more about this function later in this chapter.) We can nicely test the results of operations with calls to the println() function. For example, enter the following statement into the Text Editor area of the Processing window:

```
println( 5 * 7 );
```

When we run this program, Processing performs the multiplication operation 5 * 7 and displays the result in the console:

35

Likewise, if we enter the following statements,

```
println(4 + 6);
println(8 - 3);
```

and run this program, Processing performs the addition and subtraction operations, and we see the following results in the console output:

```
10
5
```

## Integer Division

As we have learned, in Processing (as in most programming languages), any arithmetic operation in which both of the operands are int values always produces an int value. This includes division. However, we need to be careful when we perform division with int values.

To illustrate how Processing performs division with int values, it may be helpful to think of the kind of method you probably used when you first learned to do division in school, entirely with integers. For example, using this method to perform 16 ÷ 5, you begin with

![](img/d1536b76dc9068b304a24b0563beff53_88_0.png)

Next, you determine the largest number that can be multiplied by 5 without going over 16. This turns out to be 3. Thus, you multiply 5 by 3 to get 15. You then subtract 15 from 16 and discover that you have a remainder of 1.

![](img/d1536b76dc9068b304a24b0563beff53_88_1.png)

Thus, the answer to this division operation is “3 remainder 1.” You can write this answer in such a form as

![](img/d1536b76dc9068b304a24b0563beff53_88_2.png)

Integer division in Processing operates in a similar way. However, there is a key difference: in Processing, the remainder is of an integer division operation is essentially discarded. For example, the operation

```
16 / 5
```

produces 3 as its result. We can verify this by typing the following program into the Text Editor area of the Processing window:

```
println(16 / 5);
```

When we run this one-line program, we see the following output in the console:

```
3
```

On a calculator, we would get 3.2 as the result of this division operation. However, in Processing, whenever an int value does not evenly divide another int value, an int value is the result and any fractional remainder is discarded. It is as if the fractional portion of the quotient that we would normally get is simply chopped off. Thus, the result of 16 / 5 in Processing is 3 (not 3.2).

Here are some other examples:
4 / 2 result: 2
5 / 2 result: 2 (not 2.5)
1 / 2 result: 0 (not 0.5)

We can test these integer division operations by placing them in calls to the println() function.

```
println( 4 / 2 );
println( 5 / 2 );
println( 1 / 2 );
```

When we run the program containing these statements, we see the following results of these integer division operations output to the console:

```
2
2
0
```

It's very important to remember that integer division works this way in Processing. Dividing one int value by another int value always produces a quotient that is an int value.

## Calculating the Remainder with the Modulo Operator: %

Thinking of how you did integer division when you were younger is also helpful in another way. The previous example we considered,

![](img/d1536b76dc9068b304a24b0563beff53_89_0.png)

helps to illustrate why the integer division operation 16 / 5 produces a quotient of 3 in Processing (and not 3.2), but it also reminds us how we worked with remainders when we first learned to do division entirely with integers.

Like many programming languages, Processing includes the modulo operator % for calculating the remainder that results from an integer division operation.

We now know that, in Processing, the operation 16 / 5 produces a quotient of 3 and essentially discards a remainder of 1. However, this remainder after performing integer division is exactly what Processing's modulo operator (%) gives us. To illustrate, consistent with our current example, the modulo operation

```
16 % 5
```

does indeed produce the following result in Processing:

```
1
```

We can verify this result by typing the following program into the Text Editor area of the Processing window:

```
println(16 % 5);
```

When we run this one-line program, we do indeed see the following remainder output to the console:

```
1
```

Here are some other examples of the modulus (remainder) operation:

```
4 % 2 result: 0 (4 / 2 = 2 with a remainder of 0)
5 % 2 result: 1 (5 / 2 = 2 with a remainder of 1)
8 % 5 result: 3 (8 / 5 = 1 with a remainder of 3)
```

If we test these operations with calls to the println() function, as in the following program,

```
println(4 % 2);
println(5 % 2);
println(8 % 5);
```

then we see the following remainders output to the console:

```
0
1
3
```

## float Arithmetic

Processing is also similar to many other programming languages in the way it performs arithmetic involving float values (numbers with decimal points). The important principle to bear in mind when performing arithmetic with float values in Processing is this:

> If one or both of the operands is a float value, then the result will also be a float value.

In other words, if even one of the operands has decimal places, then the result will also have decimal places.

## Examples

```
5.0 + 2.0 result: 7.0
5.0 + 2 result: 7.0
5 + 2.0 result: 7.0

5.0 * 2.0 result: 10.0
5.0 * 2 result: 10.0
5 * 2.0 result: 10.0
```

```
5.0 - 2.0 result: 3.0
5.0 - 2 result: 3.0
5 - 2.0 result: 3.0

5.0 / 2.0 result: 2.5
5.0 / 2 result: 2.5
5 / 2.0 result: 2.5
```

Here, too, we can verify such results with calls to the println() function, as in the following program:

```
println(5.0 / 2.0);
println(5.0 / 2);
println(5 / 2.0);
```

When we run this program, we see the following quotients output to the console:

```
2.5
2.5
2.5
```

## float Fractions

Arithmetic operations with float values usually produces results that are similar to what is produced if we perform the same arithmetic on a calculator. However, this is not always the case. When using float values, there is a very important fact that we need to remember:

> Computers sometimes produce inaccurate results when fractions are involved.

As evidence of computer inaccuracy in working with fractions, note that the following statement,

```
println(1.0 / 3.0);
```

produces the following output to the console:

```
0.33333334
```

The 4 in the last digit is obviously incorrect. Similarly, the following statement,

```
println(0.6 + 0.1);
```

produces the following incorrect output to the console instead of 0.7:

```
0.70000005
```

When programming in Processing, we need to remember to be careful regarding float values, especially ones that have more than a few digits to the right of the decimal point. In this book, we will use integers (int values) as often as possible.
