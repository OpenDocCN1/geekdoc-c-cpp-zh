computed as follows:

```
for (i=0; i<n; i++)
    for (j=0; j<n; j++)
        histogram[I[i,j]]++
```

Discuss the advantages and disadvantages of the two following partitioning strategies for computing an image histogram in parallel:

+   a. The histogram slots are partitioned between processors.
+   b. The input image is partitioned between processors.

4. Another well-known HPC ranking is the Graph500 project. Study the website www.graph500.org and answer the following questions:

+   a. What is the utilized benchmark and how is performance measured?
+   b. What is the measured performance and the specification of the top-ranked system?
+   c. What are some of the advantages and disadvantages compared to the aforementioned TOP500 project?

5. Write down all the prime numbers between 1 and 1000 on the board. At each step, you are allowed to erase two numbers on the board (say, x and y) and in place of the two erased numbers write the number x + y + x . y. Repeat this process over and over until only a single number remains (call it Q). Over all possible combination of numbers, what is the smallest value of Q? Assume we have already precomputed the n prime numbers between 1 and 1000. Moreover, we use a third-party library for arbitrary long integers¹ and thus do not need to worry about potential overflow of integers.

+   (i) Prove that the operation x ○ y := x + y + x . y is commutative and associative.
+   (ii) Using the result of (i), how can we efficiently parallelize this algorithm?
+   (iii) Investigate the runtime of the algorithm on p processor. Discuss the result.