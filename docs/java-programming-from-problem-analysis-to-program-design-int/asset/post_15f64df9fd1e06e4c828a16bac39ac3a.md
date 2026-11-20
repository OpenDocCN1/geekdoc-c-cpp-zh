
## LITERALS (CONSTANTS)

Some authors call values such as 23 and -67 integer literals or integer constants or simply integers; values such as 12.34 and 25.60 are called floating-point literals or floating-point constants or simply floating-point numbers; and values such as 'a' and '5' are called character literals, character constants, or simply characters.

## Arithmetic Operators and Operator Precedence

One of the most important features of a computer is its ability to calculate. You can use the standard arithmetic operators to manipulate integral and floating-point data types.

Java has five arithmetic operators:

**Arithmetic Operators:** + (addition), - (subtraction or negation), * (multiplication), / (division), % (modulus or remainder)

You can use these operators with both integral and floating-point data types. When you use / with the integral data type, it gives the quotient in integer form. That is, integral division truncates any fractional part; there is no rounding. Similarly, when you use % with the integral data type, it gives the remainder in integer form. (Examples 2-2 and 2-3 clarify how the operators / and % work with integral and floating-point data types.)

Since junior high school, you have probably worked with arithmetic expressions such as the following:

- (i) -5
- (ii) 8 - 7
- (iii) 3 + 4
- (iv) 2 + 3 * 5
- (v) 5.6 + 6.2 * 3
- (vi) x + 2 * 5 + 6 / y

In expression (vi), x and y are some unknown numbers. Formally, an arithmetic expression is constructed by using arithmetic operators and numbers. The numbers and alphabetical symbols in the expression are called operands. Moreover, the numbers and alphabetical symbols used to evaluate an operator are called the operands for that operator.

In expression (i), the operator - (subtraction) is used to specify that the number 5 is negative. Moreover, in the expression -5, has only one operand, which is 5. Operators that have only one operand are called unary operators.

In expression (ii), the symbol - is used to subtract 7 from 8. In this expression, - has two operands, 8 and 7. Operators that have two operands are called binary operators.

**Unary operator:** An operator that has only one operand.

**Binary operator:** An operator that has two operands.

In the expression (iii), 3 and 4 are the operands for the operator +. Because the operator + has two operands, in this expression, + is a binary operator. Now consider the following expression:

`+27`

In this expression, the operator + is used to indicate that the number 27 is positive. Here, because + has only one operand, it acts as a unary operator.

From the preceding discussion, it follows that - and + can be unary or binary arithmetic operators. However, the arithmetic operators *, /, and % are binary and must have two operands.

The following examples show how arithmetic operators—especially / and %—work with integral data types. As you can see from these examples, the operator / represents the quotient in ordinary division when used with integral data types.

### EXAMPLE 2-2

| Arithmetic Expression | Result | Description |
| :--- | :--- | :--- |
| 2 + 5 | 7 | |
| 13 + 89 | 102 | |
| 34 - 20 | 14 | |
| 45 - 90 | -45 | |
| 2 * 7 | 14 | |
| 5 / 2 | 2 | In the division 5 / 2, the quotient is 2 and the remainder is 1. Therefore, 5 / 2 with the integral operands evaluates to the quotient, which is 2. |
| 14 / 7 | 2 | |
| 34 % 5 | 4 | In the division 34 / 5, the quotient is 6 and the remainder is 4. Therefore, 34 % 5 evaluates to the remainder, which is 4. |
| 4 % 6 | 4 | In the division 4 / 6, the quotient is 0 and the remainder is 4. Therefore, 4 % 6 evaluates to the remainder, which is 4. |

The following Java program evaluates the preceding expressions:

```
// This program illustrates how integral expressions evaluate.

public class Example2_2
{
   public static void main(String[] args)
   {
      System.out.println("2 + 5 = " + (2 + 5));
      System.out.println("13 + 89 = " + (13 + 89));
      System.out.println("34 - 20 = " + (34 - 20));
      System.out.println("45 - 90 = " + (45 - 90));
      System.out.println("2 * 7 = " + (2 * 7));
      System.out.println("5 / 2 = " + (5 / 2));
      System.out.println("14 / 7 = " + (14 / 7));
      System.out.println("34 % 5 = " + (34 % 5));
      System.out.println("4 % 6 = " + (4 % 6));
   }
}
```

### Sample Run

```
2 + 5 = 7
13 + 89 = 102
34 - 20 = 14
45 - 90 = -45
2 * 7 = 14
5 / 2 = 2
14 / 7 = 2
34 % 5 = 4
4 % 6 = 4
```

NOTE You should be careful when evaluating the mod operator with negative integer operands. You might not get the answer you would expect. For example, -34 % 5 = -4, because in the division -34 / 5, the quotient is -6 and the remainder is -4. Similarly, 34 % 5 = -4, because in the division -34 / 5, the quotient is -6 and the remainder is 4. Also -34 % -5 = -4, because in the division -34 / 5, the quotient is 6 and the remainder is -4.

### EXAMPLE 2-3

The following Java program evaluates various floating-point expressions. (The details are left as an exercise for you.)

```
// This program illustrates how floating-point expressions evaluate.

public class Example2_3
{
   public static void main(String[] args)
   {
      System.out.println("5.0 + 3.5 = " + (5.0 + 3.5));
      System.out.println("3.0 + 9.4 = " + (3.0 + 9.4));
      System.out.println("16.4 - 5.2 = " + (16.4 - 5.2));
      System.out.println("4.2 * 2.5 = " + (4.2 * 2.5));
      System.out.println("5.0 / 2.0 = " + (5.0 / 2.0));
      System.out.println("34.5 / 6.0 = " + (34.5 / 6.0));
      System.out.println("34.5 % 6.0 = " + (34.5 % 6.0));
      System.out.println("34.5 % 6.5 = " + (34.5 % 6.5));
      System.out.println("34.5 % 6.5 = " + (34.5 % 6.5));
   }
}
```

### Sample Run

```
5.0 + 3.5 = 8.5
3.0 + 9.4 = 12.4
16.4 - 5.2 = 11.2
4.0 * 2.5 = 10.0
6.0 / 2.5 = 2.5
34.5 / 6.0 = 5.75
34.5 % 6.0 = 4.5
34.5 / 6.5 = 5.3076923076923075
34.5 % 6.5 = 2.0
```

## Order of Precedence

When more than one arithmetic operator is used in an expression, Java uses the operator precedence rules to determine the order in which the operations are performed to evaluate the expression. According to the order of precedence rules for arithmetic operators:

```
*, /, %
```

have a higher level of precedence than:

```
+, -
```

Note that the operators *, /, and % have the same level of precedence. Similarly, the operators + and - have the same level of precedence.

When arithmetic operators have the same level of precedence, operations are performed from left to right. To avoid confusion, you can use parentheses to group arithmetic expressions.

### EXAMPLE 2-4

Using the order of precedence rules,

```
3 * 7 - 6 + 2 * 5 / 4 + 6
```

means the following:

```
= (((3 * 7) - 6) + ((2 * 5) / 4)) + 6
= ((21 - 6) + (10 / 4)) + 6   (Evaluate *)
= (21 - 6) + 2) + 6   (Evaluate /. Note that this is an integer division.)
= ((15 + 2) + 6   (Evaluate -)
= 17 + 6   (Evaluate first +)
= 23   (Evaluate +)
```

Note that using parentheses in the preceding expression clarifies the order of precedence.

Because arithmetic operators are evaluated from left to right, unless parentheses are present, the associativity of arithmetic operators is said to be from left to right.

Character arithmetic: Since the char data type is also an integral data type, Java allows you to perform arithmetic operations on char data. You should use this ability carefully. There is a difference between the character '8' and the integer 8. The integer value of 8 is 8. The integer value of '8' is 56, which is the Unicode collating sequence of the character '8'.

When evaluating arithmetic expressions, 8 + 7 = 15, '8' + '7' = 56 + 55, yields 111, and '8' + 7 = 56 + 7, yields 63. Furthermore, '8' * '7' = 56 * 55 = 3080.

These examples illustrate that many things can go wrong when you perform character arithmetic. If you must use arithmetic operations on the char type data, do so with caution.

## Expressions

To this point, we have discussed only arithmetic operators. In this section, we discuss arithmetic expressions in detail. (Arithmetic expressions were introduced in the last section.)

If all operands (that is, numbers) in an expression are integers, the expression is called an integer expression. If all operands in an expression are floating-point numbers, the expression is called a floating-point or decimal expression. An integral expression yields an integral result; a floating-point expression yields a floating-point result. Looking at some examples will help clarify these definitions.

### EXAMPLE 2-5

Consider the following Java integral expressions:

```
2 + 3 * 5
3 + x - y / 7
x + 2 * (y - z) + 18
```

In these expressions, x, y, and z represent variables of the integral type; that is, they can hold integer values. (Variables are discussed later in this chapter.)
