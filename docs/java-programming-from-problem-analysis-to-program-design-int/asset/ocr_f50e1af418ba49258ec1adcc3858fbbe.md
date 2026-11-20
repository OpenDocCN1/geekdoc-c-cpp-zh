# PROGRAMMING EXAMPLE: Fibonacci Number

So far, you have seen several examples of loops. Recall that in Java, while loops are used when a certain statement(s) must be executed repeatedly until certain conditions are met. The following program uses a while loop to find a Fibonacci number.

Consider the following sequence of numbers:

1, 1, 2, 3, 5, 8, 13, 21, 34, ...

Given the first two numbers of the sequence (say, $a_1$ and $a_2$), the nth number $a_n$, $n >= 3$, of this sequence is given by:

```
$a_n = a_{n-1} + a_{n-2}$
```

Thus:

```
$a_3 = a_2 + a_1 = 1 + 1 = 2,$
$a_4 = a_3 + a_2 = 2 + 1 = 3,$
and so on.
```

Such a sequence is called a Fibonacci sequence. In the preceding sequence, $a_2 = 1$ and $a_1 = 1$. However, given any first two numbers, using this process, you can determine the nth number, $a_n$, $n >= 3$, of the sequence. The number determined this way is called the nth Fibonacci number. Suppose $a_2 = 6$ and $a_1 = 3$.

Then:

```
$a_3 = a_2 + a_1 = 6 + 3 = 9; a_4 = a_3 + a_2 = 9 + 6 = 15.$
```

Next, we write a program that determines the nth Fibonacci number given the first two numbers.

**Input:** The first two numbers of the Fibonacci sequence and the position of the desired Fibonacci number in the Fibonacci sequence

**Output:** The nth Fibonacci number

# PROBLEM ANALYSIS AND ALGORITHM DESIGN

To find, say, the 10th Fibonacci number of a sequence, you must first find $a_9$ and $a_8$, which requires you to find $a_7$ and $a_6$ and so on. Therefore, to find $a_{10}$, you must first find $a_3, a_4, a_5 ... a_9$. This discussion translates into the following algorithm:

+   1. Get the first two Fibonacci numbers.
+   
+   2. Get the position of the desired number in the Fibonacci sequence. That is, get the position, n, of the number in the Fibonacci sequence.