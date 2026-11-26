
To this purpose it is useful to recall that when reading an element of a vector (input [i] in this case) a program performs the following operations:

- it reads the memory location corresponding to the beginning of the vector, which is stored in the pointer to the vector (input in this case);
- it adds, to this memory location, a quantity which is the product of the index of the element to be read (i in this case), and the number of bytes required to store a vector element (in this case, the vector contains float types and therefore the number of bytes is 4);
- it reads the memory location resulting from the previous operations.

This explains why reading the content of a single variable is faster than reading the content of a vector element. For this reason, i.e., to avoid many repetitions of the operations listed above, it is preferable to copy the content of a vector element which is to be used several times throughout the program into an auxiliary variable.

Continuing the analysis of the code, note that the index j is increased until it reaches the point where the content of the variable datum needs to be inserted. The order in which the two conditions in the while are executed is important. Indeed, during step i of the external cycle, the output vector has been already filled up to index i - 1. When the index j reaches the value i, the internal cycle is interrupted because the first condition of the while command is no longer satisfied. This is crucial for the program to work properly. If, at that point, the program also checked whether the second condition is fulfilled, it would have to read the contents of output [i] which has not yet been defined and the result of this operation is unpredictable. The conditions are evaluated from left to right, and their evaluation is interrupted as soon as a condition is decisive. Thus, the order of the conditions inside a control flow command is fundamental.

Once it has been established that the element datum needs to be inserted in the position j, all elements of the output vector with index j <= k < i are moved one position to the right to make room for datum (lines 11-12). Care is needed to ensure this displacement starts from the rightmost element in order to avoid overwriting the elements which have not yet been copied in the new position.

### 15.2.1 Insertion sort analysis

We now analyze the number of operations which are to be performed inside the function naiveInsertSort to sort N data, i.e., when size = N. Assuming that each elementary operation is executed within the same number of computer clock cycles, this number of operations is proportional to the actual execution time. This approximation is not fully correct, but sufficient for the level of approximation used here.

The external cycle (line 5) is repeated N times. Therefore, the operations executed within it must be multiplied by a factor N. More specifically, we need to evaluate how many operations are involved in the i-th cycle and then sum them. Lines 6, 7 and 14 contain a fixed number of operations, that we call n1.

The duration of the while cycle (line 8) depends on the position where the element datum is inserted, which in turn depends on the sequence of numbers which are read in input. Here, we can only make an estimate based on the hypothesis that the sequence of input numbers is a typical random sequence, i.e., it is neither partially nor completely sorted. During the i-th step of the external cycle, i - 1 data were already sorted. Assuming there are no correlations between these already stored data and the element we want to insert, we expect datum to be inserted in a position around i/2. So, the first internal cycle (line 8) lasts for i/2 steps on average, and each one of these consists of a fixed number n2 of operations. The second internal cycle (line 11) runs for i/2 steps on average, and each one of these consists of a fixed number n3 of operations.

A precise estimate of n1, n2 and n3 is beyond the scope of this textbook. It depends on many details, such as the compiler and the hardware characteristics of the used computer. Omitting their exact values, we just recall that they are fixed numbers, i.e., of order O(1) (in this particular case, they are all not much more than about ten operations).

If we bring together the information gathered so far regarding the number of operations, and using the fact that \(\sum_{i=1}^N i = N(N + 1)/2\), we have

\(\sum_{i=1}^N (n_1 + n_2 \frac{i}{2} + n_3 \frac{i}{2}) = n_1 N + \frac{n_2 + n_3}{2} \frac{N(N+1)}{2} = O(N^2) , (15.1)\)

where the summation corresponds to the external cycle.

Thus, the Insertion sort algorithm is of order N^2. A correct execution of the Hands on 15.2 should have led to the same finding. In the following sections, the same data sorting problem is solved in much more efficient ways using faster algorithms, that make use of recursion.

First, however, let us comment on how the code can be optimized. A function executing a certain algorithm can be programmed in many different ways. Code optimization is the search for the most efficient one among these. In terms of the mathematical expressions in (15.1) this corresponds to minimizing the coefficients $n_1$, $n_2$ and $n_3$ (if we did not write some awful code, the power of $N$ should not vary!). Of course such a search has a cost, namely the time it takes the programmer to find it. It is therefore important to understand a priori where in the program optimization could lead to better results. For example, referring again to expression (15.1), it is clearly more useful to decrease the coefficients $n_2 \propto n_3$, which are multiplied by a term of order $N^2$, rather than $n_1$ which is multiplied by a term of order $N$. Several techniques (and many "tricks") exist to obtain such optimization: one of which we already saw, namely, using an auxiliary variable, and others will be shown throughout the following chapters.

### 15.2.2 Improving Insertion sort

Before passing on to more efficient algorithms, let us still discuss a little more the Insertion sort algorithm and show how it is possible to improve the performance of an algorithm with essentially little effort. We just saw how the execution time of this algorithm grows as $\mathcal{O}(N^2)$. The memory needed during execution is $2N$, as it uses one vector in input and another in output. Even if the powers of $N$ with which these resources grow cannot be improved upon (unless we change algorithm), by optimizing the program we can decrease the coefficients.

### Hands on 15.3 - Insertion sort with less memory

![](img/570d1241c963f2cc16893c13be889b10_471_0.png)

Suppose that the main limitation of the computer we are using is the memory used by the Insertion sort algorithm. Adapt the program written in the Hands on 15.1 such that the data are kept in one sole vector. At the beginning this vector contains the input data, while at the end it contains the sorted data.

The required memory space can be decreased only down to \( N \): below it is impossible as the \( N \) data have to be memorized! However, also simplifying by a simple factor 2 may be important for large \( N \). All algorithms treated in the remainder of this chapter use a total memory of \( N \) locations, i.e., the minimum required. The Listing 15.2 contains a possible function using one sole data vector while executing Insertion sort.

The data vector is sorted from left to right, i.e., starting from the elements with smaller index. At the \( i \)th cycle the elements with index lower than \( i \) are sorted correctly and the algorithm is concerned with inserting data[i] in the correct position. To this purpose, a copy of this element, datum, is compared to the sorted elements starting from the largest one and going down. The elements which are larger than datum move one position to the right to make room for datum.

Also for this version of the algorithm there exists a parallel with the commonly used method for sorting cards: the only difference with respect to the one mentioned earlier is that here we start with all cards in our hands.

```
void insertionSort(float *data, int size) {
   int i, j;
   float datum;

   for (i = 1; i < size; i++) {
      datum = data[i];
      j = i - 1;
      while (j >= 0 && data[j] > datum) {
         data[j + 1] = data[j];
         j--;
      }
      data[j + 1] = datum;
   }
}
```

Listing 15.2 A function executing Insertion sort using one sole data vector.

A calculation similar to the previous one allows us to obtain the number of operations this function takes to sort \( N \) datapoints. For each external cycle (line 5), lines 6, 7 and 12 execute a fixed number \( n'_1 \) of operations. In turn, each time the internal cycle (lines 8-11) is executed, a fixed number \( n'_2 \) of operations are executed. A similar reasoning to the one we made above suffices to establish that during the \( i \)-th step of the external cycle the internal cycle is executed \( i/2 \) times on average. Thus, the total number
