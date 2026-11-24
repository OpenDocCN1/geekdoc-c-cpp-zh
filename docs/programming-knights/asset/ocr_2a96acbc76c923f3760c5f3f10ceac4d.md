The following sections describe exactly how each of these operators work, and the order of operations for each of them.

# Exponentiation (**)

Many students first learn to associate the caret symbol (^) with exponentiation because that key is typically linked to exponentiation on most calculators that students use in grade school. However, in most programming languages, the caret symbol is either not defined or means something very different than exponentiation.

Some programming languages don't define exponentiation through an operator at all, but python does. The operator is defined to work for real numbers. Here are several examples of its use:

```
>>> 2 ** 3
8
>>> 3 ** 5
243
>>> 4 ** 10
1048576
>>> 25 ** -.5
0.2
>>> 2 ** -3
0.125
>>> 9999 ** 0
1
>>> -5 ** -3
-0.008
>>> -5 ** 3
-125
>>> 1.6743 ** 2.3233
3.311564089370817
```

If both operands to an exponentiation operation are integers and the answer is an integer, then it will be expressed as one. If both operands are integers but the answer isn't, then the answer will be expressed as a real number with decimals. As the examples above illustrate, if an exponent b is negative, then a**b is defined as 1/a**b. (Technically, this rule is true for all exponents, not just negative ones.)

# Integer division (//)

• Python provides a second division operator, //, which performs integer division. In particular, the answer of an integer division operation is always an integer. In particular, a/b is defined as the largest number of whole times b divides into a. Here are a few examples of evaluating expressions with integer division:

```
>>> 25/4
6
>>> 13//6
2
```