BigInteger.ONE. Otherwise, lines 12–13 perform the recursion step using BigInteger methods multiply and subtract to implement the calculations required to multiply number by the factorial of number - 1. The program’s output shows that BigInteger handles the large values produced by factorial calculation.

# Calculating Factorials with Lambdas and Streams

If you’ve read Chapter 17, consider doing Exercise 18.28, which asks you to calculate factorials using lambdas and streams, rather than recursion.

# 18.5 Example Using Recursion: Fibonacci Series

The Fibonacci series,

0, 1, 1, 2, 3, 5, 8, 13, 21, ...

begins with 0 and 1 and has the property that each subsequent Fibonacci number is the sum of the previous two. This series occurs in nature and describes a form of spiral. The ratio of successive Fibonacci numbers converges on a constant value of 1.618..., a number that has been called the golden ratio or the golden mean. Humans tend to find the golden mean aesthetically pleasing. Architects often design windows, rooms and buildings whose length and width are in the ratio of the golden mean. Postcards are often designed with a golden-mean length-to-width ratio.

The Fibonacci series may be defined recursively as follows:

```
fibonacci(0) = 0
fibonacci(1) = 1
fibonacci(n) = fibonacci(n - 1) + fibonacci(n - 2)
```

There are two base cases for the Fibonacci calculation: fibonacci(0) is defined to be 0, and fibonacci(1) to be 1. Figure 18.5 calculates the nth Fibonacci number recursively, using method fibonacci (lines 9–18). Method main (lines 20–26) tests fibonacci, displaying the Fibonacci values of 0–40. The variable counter created in the for header (line 22) indicates which Fibonacci number to calculate for each iteration of the loop. Fibonacci numbers tend to become large quickly (though not as quickly as factorials). Therefore, we use type BigInteger as the parameter type and the return type of method fibonacci.

```
// Fig. 18.5: FibonacciCalculator.java
// Recursive fibonacci method.
import java.math.BigInteger;

public class FibonacciCalculator {
   private static BigInteger TWO = BigInteger.valueOf(2);

   // recursive declaration of method fibonacci
   public static BigInteger fibonacci(BigInteger number) {
      if (number.equals(BigInteger.ZERO) ||
         number.equals(BigInteger.ONE)) { // base cases
         return number;
      }
```