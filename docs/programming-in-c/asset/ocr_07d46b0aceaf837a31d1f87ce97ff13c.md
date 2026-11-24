= 2 * 3 = 6
now var = var + 1 = 4

Since var is greater than num we go to step 6 and print factorial as 6 and End the program. The above program will work correctly for a positive integer only.

# Generation of Fibonacci Sequence

There are a number of sequences in mathematics and fibonacci is one such sequence. Its first element is 0, and the second is 1. Thereafter, the next element is the sum of the previous two numbers. For instance,

```
fib[0] = 0
fib[1] = 1
fib[2] = fib[1] + fib[0] = 1+0 = 1
fib[3] = fib[2] + fib[1] = 1+1 = 2
fib[4] = fib[3] + fib[2] = 2+1 = 3
fib[5] = fib[4] + fib[3] = 3+2 = 5
```

Therefore, if the total number of elements in the series is given, then the series can be computed. The algorithm is simple.

# 7. Algorithm fibonacci sequence

```
Fib (int i)
Step 1: fib[0] = 0, fib[1] = 1, int i = 2, int array fib[20]
Step 2: print fib[0] and fib[1]
Step 3: while (i<20)
{
    fib[i] = fib[i-1] + fib[i-2]
    print fib[i]
    i ++ ;
}
```

This program will calculate the first 20 Fibonacci numbers. This is achieved by the while loop.

In the above algorithm, we have declared an array fib[20]. This means the size of the array is 20. It is the convention in C and the languages derived from it to denote the first element of the array with a subscript 0, like fib[0] and in this 20 element array the last element is fib[19]. Let us verify whether the algorithm works correctly.

```
fib[2] = fib[2-1] + fib[2-2]
= fib[1] + fib[0]
= 1 + 0 = 1

Similarly, fib[3] = fib[2] + fib[1]
= 1 + 1 = 2
```

Thus, the algorithm works correctly.