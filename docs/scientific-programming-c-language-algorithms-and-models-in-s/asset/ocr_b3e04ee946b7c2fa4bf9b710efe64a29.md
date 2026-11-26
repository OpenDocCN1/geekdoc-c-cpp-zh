It is interesting to discuss some examples which include both logical and relational operators. What is the value of the variable b after executing the following statements ?

```
a = 2;
b = a == 2;
```

The answer is easy. First the expression a == 2 is evaluated since the equal operator == has a higher priority than the assignment operator =, and it is true. This result is set to the variable b, which therefore takes on the value 1.

```
a = 2; b = c; c = 5;
b = a >= c > b;
```

In this case the variable b takes on the value 0, as the variable a is smaller than the variable c, hence the expression a >= c is false.

The logical operators && || ! all have the same priority. Instead, the operators == and != have a lower priority than the former ones, but between them have an equal priority.

The sizeof() operator returns the number of bytes in memory for a given expression or variable type. For instance, the number of bytes of an int variable on a given system can be retrieved by including the following lines of code

```
a = sizeof(int);
```

where the variable a contains the desired information. The use of the sizeof() operator is discussed in more detail in Chapter 10.

Finally, we discuss the cast or conversion operator. In Section 3.3.1 we discussed implicit type conversion or promotion in mixed expressions. It is possible to perform an explicit type conversion to use, for example, an integer variable in decimal format without changing the variable in a permanent way. The cast operator is a unary operator which has a higher priority than the binary operators, as is the case for all unary operators.

The Syntax of the cast operator is

```
(new type) operand
```

Consider the following statements:

```
int i = 3;
double a;
a = (double) i / 2;
```