+   10. The volume of a sphere is given by
+   
+   \( V = \frac{4}{3}\pi r^3 \)
+   
+   If the radius is given by a variable radius that contains a floating-point value, write a Python expression for the volume.

+   11. What is the value of 1729 // 10 and 1729 % 10?

+   12. If n is a positive number, what is (n // 10) % 10?

**Practice It** Now you can try these exercises at the end of the chapter: R2.3, R2.5, P2.4, P2.5.

# Common Error 2.2

# Roundoff Errors

Roundoff errors are a fact of life when calculating with floating-point numbers. You probably have encountered that phenomenon yourself with manual calculations. If you calculate 1 / 3 to two decimal places, you get 0.33. Multiplying again by 3, you obtain 0.99, not 1.00.

In the processor hardware, numbers are represented in the binary number system, using only digits 0 and 1. As with decimal numbers, you can get roundoff errors when binary digits are lost. They just may crop up at different places than you might expect.

Here is an example.

```
price = 4.35
quantity = 100
total = price * quantity   # Should be 100 * 4.35 = 435
print(total)               # Prints 434.99999999999994
```

In the binary system, there is no exact representation for 4.35, just as there is no exact representation for 1/3 in the decimal system. The representation used by the computer is just a little less than 4.35, so 100 times that value is just a little less than 435.

You can deal with roundoff errors by rounding to the nearest integer or by displaying a fixed number of digits after the decimal separator (see Section 2.5.3).

# Common Error 2.3

# Unbalanced Parentheses

Consider the expression

```
((a + b) * t / 2 * (1 - t)
```

What is wrong with it? Count the parentheses. There are three ( and two ). The parentheses are *unbalanced*. This kind of typing error is very common with complicated expressions.

Now consider this expression.

```
((a + b) * t) / (2 * (1 - t)
```

This expression has three ( and three ), but it still is not correct. In the middle of the expression,

```
(a + b) * t) / (2 * (1 - t)
↑
```

there is only 1 ( but two ), which is an error. At any point in an expression, the count of ( must be greater than or equal to the count of ), and at the end of the expression the two counts must be the same.

Here is a simple trick to make the counting easier without using pencil and paper. It is difficult for the brain to keep two counts

![](bbox=[0.76, 0.82, 0.92, 0.92])