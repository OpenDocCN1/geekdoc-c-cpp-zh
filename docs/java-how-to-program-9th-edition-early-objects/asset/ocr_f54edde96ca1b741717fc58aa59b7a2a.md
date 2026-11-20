Method main (lines 16–21) displays the factorials of 0–21. The call to the factorial method occurs in line 20. Method factorial receives a parameter of type long and returns a result of type long. The program’s output shows that factorial values become large quickly. We use type long (which can represent relatively large integers) so the program can calculate factorials greater than 12!. Unfortunately, the factorial method produces large values so quickly that we exceed the largest long value when we attempt to calculate 21!, as you can see in the last line of the program’s output.

Due to the limitations of integral types, float or double variables may ultimately be needed to calculate factorials of larger numbers. This points to a weakness in some programming languages—namely, that they aren’t easily extended with new types to handle unique application requirements. As we saw in Chapter 9, Java is an extensible language that allows us to create arbitrarily large integers if we wish. In fact, package java.math provides classes BigInteger and BigDecimal explicitly for arbitrary precision calculations that cannot be performed with primitive types. You can learn more about these classes at

download.oracle.com/javase/6/docs/api/java/math/BigInteger.html download.oracle.com/javase/6/docs/api/java/math/BigDecimal.html

# Reimplementing Class FactorialCalculator Using Class BigInteger

Figure 18.4 reimplements class FactorialCalculator using BigInteger variables. To demonstrate larger values than what long variables can store, we calculate the factorials of the numbers 0–50. Line 3 imports class BigInteger from package java.math. The new factorial method (lines 8–15) receives a BigInteger as an argument and returns a BigInteger.

```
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