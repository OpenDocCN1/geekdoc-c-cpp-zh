```
18 System.out.printf("%d! = %d%n", counter, factorial(counter));
19 }
20 }
21 }
```

```
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
...
12! = 479001600 — 12! causes overflow for int variables
...
20! = 2432902008176640000
21! = -4249290049419124848 — 21! causes overflow for long variables
```

# Fig. 18.3 | Recursive factorial method. (Part 2 of 2.)

Method main (lines 15–20) displays the factorials of 0–21.1 The call to the factorial method occurs in line 18. Method factorial1 receives a parameter of type long and returns a result of type long. The program’s output shows that factorial values become large quickly. We use type long (which can represent relatively large integers) so the program can calculate factorials greater than 12!. Unfortunately, the factorial method produces large values so quickly that we exceed the largest long value when we attempt to calculate 21!, as you can see in the last line of the program’s output.

Due to the limitations of integral types, float or double variables may ultimately be needed to calculate factorials of larger numbers. This points to a weakness in some programming languages—namely, that they aren’t easily extended with new types to handle unique application requirements. As we saw in Chapter 9, Java is an extensible language that allows us to create arbitrarily large integers if we wish. In fact, package java.math provides classes BigInteger and BigDecimal explicitly for arbitrary precision calculations that cannot be performed with primitive types. You can learn more about these classes at

http://docs.oracle.com/javase/8/docs/api/java/math/BigInteger.html http://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html

Calculating Factorials with Lambdas and Streams If you’ve read Chapter 17, consider doing Exercise 18.28, which asks you to calculate factorials using lambdas and streams, rather than recursion.

# 18.4 Reimplementing Class FactorialCalculator Using BigInteger

Figure 18.4 reimplements class FactorialCalculator using BigInteger variables. To demonstrate larger values than what long variables can store, we calculate the factorials of the numbers 0–50. Line 3 imports class BigInteger from package java.math. The new

+   1. The for loops in the main methods of this book’s examples could be implemented with lambdas and streams by using IntStream and its rangeClosed and forEach methods (see Exercise 18.27).