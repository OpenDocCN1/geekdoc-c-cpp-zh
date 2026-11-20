```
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

Since BigInteger is not a primitive type, we can't use the arithmetic, relational and equality operators with BigInteger objects; instead, we must use BigInteger methods to perform these tasks. Line 10 tests for the base case using BigInteger method compareTo. This method compares the BigInteger that calls the method to the method's bigInteger argument. The method returns -1 if the BigInteger that calls the method is less than the argument, 0 if they're equal or 1 if the BigInteger that calls the method is greater than the argument. Line 10 compares the BigInteger number with the BigInteger constant ONE, which represents the integer value 1. If compareTo returns -1 or 0, then number is less than or equal to 1 (the base case) and the method returns the constant BigInteger.ONE. Otherwise, lines 13–14 perform the recursion step using BigInteger methods multiply and subtract to implement the calculations required to multiply number by the factorial of number - 1. The program's output shows that BigInteger easily handles the large values produced by the factorial calculation.

# 18.4 Example Using Recursion: Fibonacci Series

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