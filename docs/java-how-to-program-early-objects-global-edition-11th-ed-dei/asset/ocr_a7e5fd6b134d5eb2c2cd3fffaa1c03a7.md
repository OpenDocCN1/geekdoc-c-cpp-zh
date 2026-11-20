demonstrate a concept, we'll place the program's statements entirely within a single class's main method.

# Notes on Integer Division and Truncation

The averaging calculation performed by method main produces an integer result. The program's output indicates that the sum of the grade values in the sample execution is 846, which, when divided by 10, should yield the floating-point number 84.6. However, the result of the calculation total / 10 (line 23 of Fig. 4.8) is the integer 84, because total and 10 are both integers. Dividing two integers results in integer division—any fractional part of the calculation is truncated (i.e., lost). In the next section we'll see how to obtain a floating-point result from the averaging calculation.

# Common Programming Error 4.4

Assuming that integer division rounds (rather than truncates) can lead to incorrect results. For example, 7 / 4, which yields 1.75 in conventional arithmetic, truncates to 1 in integer arithmetic, rather than rounding to 2.

# A Note about Arithmetic Overflow

In Fig. 4.8, line 18

```
total = total + grade; // add grade to total
```

added each grade entered by the user to the total. Even this simple statement has a potential problem—adding the integers could result in a value that's too large to store in an int variable. This is known as arithmetic overflow and causes undefined behavior, which can lead to unintended results, as discussed at

```
http://en.wikipedia.org/wiki/Integer_overflow#Security_ramifications
```

Figure 2.7's Addition program had the same issue in line 17, which calculated the sum of two int values entered by the user:

```
int sum = number1 + number2; // add numbers, then store total in sum
```

The maximum and minimum values that can be stored in an int variable are represented by the constants Integer.MIN_VALUE and Integer.MAX_VALUE, respectively. There are similar constants for the other integral types and for floating-point types. Each primitive type has a corresponding class type in package java.lang. You can see the values of these constants in each class's online documentation. The online documentation for class Integer is located at:

```
http://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html
```

It's considered a good practice to ensure, before you perform arithmetic calculations like those in line 18 of Fig. 4.8 and line 17 of Fig. 2.7, that they will not overflow. The code for doing this is shown on the CERT website:

```
http://www.securecoding.cert.org
```

Just search for guideline "NUM00-J." The code uses the && (logical AND) and || (logical OR) operators, which are introduced in Chapter 5. In industrial-strength code, you should perform checks like these for all calculations.