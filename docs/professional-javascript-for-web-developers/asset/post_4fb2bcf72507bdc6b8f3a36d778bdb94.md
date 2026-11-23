
Four bits in each number are set to 1; however, the first bit in both numbers is 1, so that becomes 0 in the result. All of the other 1s have no corresponding 1 in the other number, so they are passed directly through to the result. The binary code 11010 is equal to 26. (Note that this is one less than when performing bitwise OR on these numbers.)

## Left Shift

The left shift is represented by two less-than signs (<<) and shifts all bits in a number to the left by the number of positions given. For example, if the number 2 (which is equal to 10 in binary) is shifted 5 bits to the left, the result is 64 (which is equal to 1000000 in binary), as shown here:

```
var oldValue = 2; //equal to binary 10
var newValue = oldValue << 5; //equal to binary 1000000 which is decimal 64
```
LeftShiftExample01.htm

![](img/aa3758c8bb399783ef1ddf650540c2c3_95_0.png)

Note that when the bits are shifted, five empty bits remain to the right of the number. The left shift fills these bits with 0s to make the result a complete 32-bit number (see Figure 3-2).

![](img/aa3758c8bb399783ef1ddf650540c2c3_95_1.png)

### FIGURE 3-2

Note that left shift preserves the sign of the number it’s operating on. For instance, if –2 is shifted to the left by five spaces, it becomes –64, not positive 64.

## Signed Right Shift

The signed right shift is represented by two greater-than signs (>>) and shifts all bits in a 32-bit number to the right while preserving the sign (positive or negative). A signed right shift is the exact opposite of a left shift. For example, if 64 is shifted to the right five bits, it becomes 2:

```
var oldValue = 64; //equal to binary 1000000
var newValue = oldValue >> 5; //equal to binary 10 which is decimal 2
```
SignedRightShiftExample01.htm

## Unsigned Right Shift

The unsigned right shift is represented by three greater-than signs (>>>) and shifts all bits in a 32-bit number to the right. For numbers that are positive, the effect is the same as a signed right shift. Using the same example as for the signed-right-shift example, if 64 is shifted to the right five bits, it becomes 2:

```javascript
var oldValue = 64;       //equal to binary 1000000
var newValue = oldValue >>> 5; //equal to binary 10 which is decimal 2
```
UnsignedRightShiftExample01.htm

For numbers that are negative, however, something quite different happens. Unlike signed right shift, the empty bits get filled with zeros regardless of the sign of the number. For positive numbers, it has the same effect as a signed right shift; for negative numbers, the result is quite different. The unsigned-right-shift operator considers the binary representation of the negative number to be the representative of a positive number instead. Because the negative number is the two's complement of its absolute value, the number becomes very large, as you can see in the following example:

```javascript
var oldValue = -64;      //equal to binary 11111111111111111111111111000000
var newValue = oldValue >>> 5; //equal to decimal 134217726
```
UnsignedRightShiftExample02.htm

When an unsigned right shift is used to shift -64 to the right by five bits, the result is 134217726. This happens because the binary representation of -64 is 11111111111111111111111111000000, but because the unsigned right shift treats this as a positive number, it considers the value to be 4294967232. When this value is shifted to the right by five bits, it becomes 00000111111111111111111111111110, which is 134217726.

## Boolean Operators

Almost as important as equality operators, Boolean operators are what make a programming language function. Without the capability to test relationships between two values, statements such as if...else and loops wouldn't be useful. There are three Boolean operators: NOT, AND, and OR.

## Logical NOT

The logical NOT operator is represented by an exclamation point (!) and may be applied to any value in ECMAScript. This operator always returns a Boolean value, regardless of the data type it's used on. The logical NOT operator first converts the operand to a Boolean value and then negates it, meaning that the logical NOT behaves in the following ways:

- If the operand is an object, false is returned.
- If the operand is an empty string, true is returned.
- If the operand is a nonempty string, false is returned.
- If the operand is the number 0, true is returned.
- If the operand is any number other than 0 (including Infinity), false is returned.
- If the operand is null, true is returned.
- If the operand is NaN, true is returned.
- If the operand is undefined, true is returned.

The following example illustrates this behavior:

```
alert(!false); //true
alert(!"blue"); //false
alert(!0); //true
alert(!NaN); //true
alert(!""); //true
alert(!12345); //false
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_97_0.png)

LogicalNotExample01.htm

The logical NOT operator can also be used to convert a value into its Boolean equivalent. By using two NOT operators in a row, you can effectively simulate the behavior of the Boolean() casting function. The first NOT returns a Boolean value no matter what operand it is given. The second NOT negates that Boolean value and so gives the true Boolean value of a variable. The end result is the same as using the Boolean() function on a value, as shown here:

![](img/aa3758c8bb399783ef1ddf650540c2c3_98_0.png)

```
alert(!!"blue"); //true
alert(!!0); //false
alert(!!NaN); //false
alert(!!""); //false
alert(!!12345); //true
```

## Logical AND

The logical AND operator is represented by the double ampersand (&&) and is applied to two values, such as in this example:

```
var result = true && false;
```

Logical AND behaves as described in the following truth table:

| OPERAND 1 | OPERAND 2 | RESULT |
|---|---|---|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

Logical AND can be used with any type of operand, not just Boolean values. When either operand is not a primitive Boolean, logical AND does not always return a Boolean value; instead, it does one of the following:

- If the first operand is an object, then the second operand is always returned.
- If the second operand is an object, then the object is returned only if the first operand evaluates to true.
- If both operands are objects, then the second operand is returned.
- If either operand is null, then null is returned.
- If either operand is NaN, then NaN is returned.
- If either operand is undefined, then undefined is returned.

The logical AND operator is a short-circuited operation, meaning that if the first operand determines the result, the second operand is never evaluated. In the case of logical AND, if the first operand is false, no matter what the value of the second operand, the result can't be equal to true.

Consider the following example:

```
var found = true;
var result = (found && someUndeclaredVariable); //error occurs here
alert(result); //this line never executes
```

This code causes an error when the logical AND is evaluated, because the variable someUndeclaredVariable isn't declared. The value of the variable found is true, so the logical AND operator continued to evaluate the variable someUndeclaredVariable. When it did, an error occurred because someUndeclaredVariable is not declared and therefore cannot be used in a logical AND operation. If found is instead set to false, as in the following example, the error won't occur:

```
var found = false;
var result = (found && someUndeclaredVariable); //no error
alert(result); //works
```

In this code, the alert is displayed successfully. Even though the variable someUndeclaredVariable is undefined, it is never evaluated, because the first operand is false. This means that the result of the operation must be false, so there is no reason to evaluate what's to the right of the &&. Always keep in mind short-circuiting when using logical AND.

## Logical OR

The logical OR operator is represented by the double pipe (||) in ECMAScript, like this:

```
var result = true || false;
```

Logical OR behaves as described in the following truth table:

| OPERAND 1 | OPERAND 2 | RESULT |
|---|---|---|
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

Just like logical AND, if either operand is not a Boolean, logical OR will not always return a Boolean value; instead, it does one of the following:

- If the first operand is an object, then the first operand is returned.
- If the first operand evaluates to false, then the second operand is returned.
- If both operands are objects, then the first operand is returned.
- If both operands are null, then null is returned.
