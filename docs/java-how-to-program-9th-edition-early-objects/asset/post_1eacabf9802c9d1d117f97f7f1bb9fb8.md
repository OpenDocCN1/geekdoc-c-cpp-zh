
that does not contain any subdirectories. At this point, all the files in the original directory have been listed and no further recursion is necessary.

## 18.3 Example Using Recursion: Factorials

Let's write a recursive program to perform a popular mathematical calculation. Consider the *factorial* of a positive integer n written n! (pronounced "n factorial"), which is the product

n · (n - 1) · (n - 2) · ... · 1

with 1! equal to 1 and 0! defined to be 1. For example, 5! is the product of 5 · 4 · 3 · 2 · 1, which is equal to 120.

The factorial of integer number (where number >= 0) can be calculated iteratively (non-recursively) using a statement as follows:

```
factorial = 1;
for ( int counter = number; counter >= 1; counter-- )
    factorial *= counter;
```

A recursive declaration of the factorial method is arrived at by observing the following relationship:

n! = n · (n - 1)!

For example, 5! is clearly equal to 5 · 4!, as shown by the following equations:

5! = 5 · 4 · 3 · 2 · 1
5! = 5 · (4 · 3 · 2 · 1)
5! = 5 · (4!)

The evaluation of 5! would proceed as shown in Fig. 18.2. Figure 18.2(a) shows how the succession of recursive calls proceeds until 1! (the base case) is evaluated to be 1, which

![](img/7bdfb16b216e105fe58410de9f72b932_805_0.png)

Fig. 18.2 | Recursive evaluation of 5!.

terminates the recursion. Figure 18.2(b) shows the values returned from each recursive call to its caller until the final value is calculated and returned.

Figure 18.3 uses recursion to calculate and print the factorials of the integers from 0–21. The recursive method factorial (lines 7–13) first tests to determine whether a terminating condition (line 9) is true. If number is less than or equal to 1 (the base case), factorial returns 1, no further recursion is necessary and the method returns 1. If number is greater than 1, line 12 expresses the problem as the product of number and a recursive call to factorial evaluating the factorial of number – 1, which is a slightly smaller problem than the original calculation, factorial( number ).

```java
// Fig. 18.3: FactorialCalculator.java
// Recursive factorial method.
public class FactorialCalculator
{
   // recursive method factorial (assumes its parameter is >= 0)
   public long factorial( long number )
   {
      if ( number <= 1 ) // test for base case
         return 1; // base cases: 0! = 1 and 1! = 1
      else // recursion step
         return number * factorial( number - 1 );
   } // end method factorial

   // output factorials for values 0-21
   public static void main( String args[] )
   {
      // calculate the factorials of 0 through 21
      for ( int counter = 0; counter <= 21; counter++ )
         System.out.printf( "%d! = %d\n", counter, factorial( counter ) );
   } // end main
} // end class FactorialCalculator
```

```text
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
...
12! = 479001600 -- 12! causes overflow for int variables
...
20! = 2432902008176640000
21! = -4249290049419124848 -- 21! causes overflow for long variables
```

Fig. 18.3 | Factorial calculations with a recursive method.

### Common Programming Error 18.1

> Either omitting the base case or writing the recursion step incorrectly so that it does not converge on the base case can cause a logic error known as infinite recursion, where recursive calls are continuously made until memory is exhausted. This error is analogous to the problem of an infinite loop in an iterative (nonrecursive) solution.

Method main (lines 16–21) displays the factorials of 0–21. The call to the factorial method occurs in line 20. Method factorial receives a parameter of type long and returns a result of type long. The program’s output shows that factorial values become large quickly. We use type long (which can represent relatively large integers) so the program can calculate factorials greater than 12!. Unfortunately, the factorial method produces large values so quickly that we exceed the largest long value when we attempt to calculate 21!, as you can see in the last line of the program’s output.

Due to the limitations of integral types, float or double variables may ultimately be needed to calculate factorials of larger numbers. This points to a weakness in some programming languages—namely, that they aren’t easily extended with new types to handle unique application requirements. As we saw in Chapter 9, Java is an extensible language that allows us to create arbitrarily large integers if we wish. In fact, package java.math provides classes BigInteger and BigDecimal explicitly for arbitrary precision calculations that cannot be performed with primitive types. You can learn more about these classes at

download.oracle.com/javase/6/docs/api/java/math/BigInteger.html download.oracle.com/javase/6/docs/api/java/math/BigDecimal.html

### Reimplementing Class FactorialCalculator Using Class BigInteger

Figure 18.4 reimplements class FactorialCalculator using BigInteger variables. To demonstrate larger values than what long variables can store, we calculate the factorials of the numbers 0–50. Line 3 imports class BigInteger from package java.math. The new factorial method (lines 8–15) receives a BigInteger as an argument and returns a BigInteger.

```java
1 // Fig. 18.4: FactorialCalculator.java
2 // Recursive factorial method.
3
4 import java.math.BigInteger;
5
6 public class FactorialCalculator
7 {
8 // recursive method factorial (assumes its parameter is >= 0)
9 public static BigInteger factorial( BigInteger number )
10 {
11 if ( number.compareTo( BigInteger.ONE ) < 0 ) // test base case
12 return BigInteger.ONE; // base cases: 0! = 1 and 1! = 1
13 else // recursion step
14 return number.multiply(
15 factorial( number.subtract( BigInteger.ONE ) ) );
16 } // end method factorial
17
18 // output factorials for values 0-50
19 public static void main( String[] args )
20 {
21 // calculate the factorials of 0 through 50
22 for ( int counter = 0; counter <= 50; counter++ )
23 System.out.printf( "%d! = %d\n", counter,
24 factorial( BigInteger.valueOf( counter ) ) );
25 } // end class FactorialCalculator
```

```text
0! = 1
1! = 1
2! = 2
3! = 6
...
21! = 51090942171709440000 --- 21! and larger values no longer cause overflow
22! = 1124000727777607680000
...
47! = 258623241511168180642964355153611979969197632389120000000000
48! = 124139155925360762708228890473733750382512486345677760000000000
49! = 6082818640342675608722216332127913678527283138947102904000000000
50! = 30414093201713378043612608166064768844377741568960512000000000000
```

Fig. 18.4 | Factorial calculations with a recursive method. (Part 2 of 2).

Since BigInteger is not a primitive type, we can't use the arithmetic, relational and equality operators with BigInteger objects; instead, we must use BigInteger methods to perform these tasks. Line 10 tests for the base case using BigInteger method compareTo. This method compares the BigInteger that calls the method to the method's BigInteger argument. The method returns -1 if the BigInteger that calls the method is less than the argument, 0 if they're equal or 1 if the BigInteger that calls the method is greater than the argument. Line 10 compares the BigInteger number with the BigInteger constant ONE, which represents the integer value 1. If compareTo returns -1 or 0, then number is less than or equal to 1 (the base case) and the method returns the constant BigInteger.ONE. Otherwise, lines 13–14 perform the recursion step using BigInteger methods multiply and subtract to implement the calculations required to multiply number by the factorial of number - 1. The program's output shows that BigInteger easily handles the large values produced by the factorial calculation.

## 18.4 Example Using Recursion: Fibonacci Series

The Fibonacci series,

```
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

begins with 0 and 1 and has the property that each subsequent Fibonacci number is the sum of the previous two. This series occurs in nature and describes a form of spiral. The ratio of successive Fibonacci numbers converges on a constant value of 1.618..., a number that has been called the golden ratio or the golden mean. Humans tend to find the golden mean aesthetically pleasing. Architects often design windows, rooms and buildings whose length and width are in the ratio of the golden mean. Postcards are often designed with a golden-mean length-to-width ratio.

```
fibonacci(0) = 0
fibonacci(1) = 1
fibonacci(n) = fibonacci(n - 1) + fibonacci(n - 2)
```

There are two base cases for the Fibonacci calculation: fibonacci(0) is defined to be 0, and fibonacci(1) to be 1. The program in Fig. 18.5 calculates the ith Fibonacci number recursively, using method fibonacci (lines 10–18). Method main (lines 21–26) tests fibonacci,
