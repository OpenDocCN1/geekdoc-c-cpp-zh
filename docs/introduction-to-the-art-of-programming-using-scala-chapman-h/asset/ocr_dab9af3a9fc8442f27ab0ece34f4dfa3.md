# Searching for Doubles (Advanced)

Careful readers might have noticed that between the section on sorts and the section on searches, a small change was made. The sorting section used an Array[Double] while the searching section used Array[Int]. The choice of the Double type for sorting was motivated by the fact that they are easy to generate and visualize. However, they are not ideal for searching. This is due to the nature of the Double type. In our discussions we have only presented the Double type as the type we use for numbers when a fractional part is required. We have glossed over the details of what is happening when the Double type. To understand the reason that Doubles are not good for search algorithms requires us to dig a bit deeper into what they are.

The term DOUBLE stands for DOUBLE PRECISION FLOATING POINT NUMBER. The Float type, which we generally ignored, is a SINGLE PRECISION FLOATING POINT NUMBER. The Float type can also represent fractional numbers, but it has a smaller range and lower precision. As with all numbers on a computer, floating point numbers, be they single or double precision, are really stored in binary. The best way to think about a floating point number is to think of numbers in normalized scientific notation. In decimal, you can think of a number in scientific notation as being in the following form,

(-1)^s * m * 10^e,

where s ∈ [0, 1], 1 ≤ m < 10 or m = 0. We call s the sign, m the mantissa, and e the exponent. Not much changes when the number goes to binary except that s, m, and e are stored in bits instead of decimal digits, and we want powers of 2 instead of 10. So scientific notation in binary would be

(-1)^s * m * 2^e.

This still does not explain why it is hard to do searching with a floating point number. The key to that comes from the fact that we only have a finite number of bits to use to store m. To understand the implication of this, consider a situation where you only have 7 decimal digits to write m. Now try to write the decimal form of the fraction 1/3. You would write (-1)^0 * 3.333333 * 10^-1. This is not exactly the same as 1/3, but it is as close as you can get with only 7 digits. The reality is that to write 1/3 in decimal you need an infinite number of digits. Lots of fractions require an infinite repeating representation in decimal.

This same thing happens in binary on the computer. Not having infinite binary digits can lead to some interesting results for factional numbers that can not be perfectly represented. To understand this, consider the following simple example from the Scala REPL.

```
scala> 0.1==1.0-0.9
res0: Boolean = false
```

Mathematically you expect the expression 0.1==1.0-0.9 to be true, but the decimal value 0.1 is an infinite repeating sequence in binary. As such, it is truncated at some point and we get an approximation. Similarly, 0.9 can not be represented perfectly either. The result is that subtracting 0.9 from 1 gives a value that is not exactly the same as the approximation to 0.1. To see how different the two are we can subtract one from the other.

```
scala> 0.1-(1.0-0.9)
```