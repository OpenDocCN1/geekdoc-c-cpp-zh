
words row and column lend such a nice visual intuition to two-dimensional arrays. They are used here in the sense of the standard arrangement illustrated above. An m-by-n array A is a collection of elements A[i][j] with 0 ≤ i < m and 0 ≤ j < n. A row of A is the collection of all elements A[i][j] for some fixed i, and a column is the collection of all elements A[i][j] for some fixed j.

The problem here is to represent an m-by-n array of elements, where each element requires size words. One approach is to store the whole first row in order, followed by the whole second row, and so on. This is called row-major order. Consider the 3-by-4 array from the illustration above. In row-major order, the elements would be placed in memory like this:

![](img/59c71329d91531d37012d04b9ebf1704_483_0.png)

In general, if array A is an m-by-n array of elements, each of which requires size words, this representation uses a single block of m×n×size words. The address to use for an array reference A[i][j] is base+(i×n×size)+(j×size), where base is the starting address of the array's block of memory.

Another array organization is column-major order, which places the whole first column in memory, followed by the whole second column, and so on. Continuing the previous example, using column-major order, the elements in the array would be placed in memory like this:

![](img/59c71329d91531d37012d04b9ebf1704_483_1.png)

In general, if array A is an m-by-n array of elements, each of which requires size words, this representation uses, as before, a single block of m×n×size words. However, the address to use for an array reference A[i][j] is computed differently. It is base+(i×size)+(j×m×size), where base is the starting address of the array's block of memory.

Now let's return to the question that started this section: which is faster, addup1 or addup2? The addup1 function adds up the whole first row, then the whole second row, and so forth. The addup2 function proceeds by columns instead. In C, arrays are allocated in row-major order. So addup1 is faster, since it accesses the elements in the same order in which they are allocated in memory. Memory hardware is optimized for sequential access, and addup1 takes advantage of that. The cost model for two-dimensional arrays is the same as before: accessing array elements sequentially is faster than accessing them non-sequentially. This cost model guides programmers toward solutions that visit array elements in the same order in which they are allocated in memory. To do this, a programmer must know whether the language system allocates arrays in row-major or column-major order.

Languages vary in how much of the representation of arrays they expose to the programmer. The C language exposes the representation through pointer arithmetic. A pointer variable p can hold the address of an array element a[i][j], in which case p+1 is the address of the element a[i][j+1] (or a[i+1][0] if j is the last index in the row). The C language specifies row-major order. It is not up to the implementation. Fortran exposes the representation less dramatically, but it is still possible to write Fortran code that depends for correctness on the array representation. The Fortran language specifies column-major order. (It is one of the few languages to do so.) Ada, by contrast, hides the array representation thoroughly. A programmer can see only that an array A behaves like a collection of separate variables, one A[i][j] for each pair of values i and j. A program cannot depend for correctness on how these values are stored in memory. An implementation of such a language could conceivably use some completely different representation for arrays. But even with a language that hides the implementation details and presents arrays as an abstract data type, programmers still know and use the appropriate cost model, favoring sequential access whenever possible. Ada language systems generally use row-major order, although they are not required to do so.

You have seen only two ways of allocating two-dimensional arrays. There are others. A common strategy is to treat a two-dimensional array as an array of pointers to one-dimensional arrays, each allocated separately. This can still be done either by rows or by columns. This illustration shows it done by rows:

![](img/59c71329d91531d37012d04b9ebf1704_484_0.png)

In general, if array A is an m-by-n array of elements, each of which requires size words, this representation uses a single block of m pointers plus m separate blocks of n×size words. The address to use for an array reference A[i][j] is computed by first finding B = A[i], the base of the ith row, using conventional one-dimensional array indexing and then finding B[j], again using conventional one-dimensional array indexing. This is the way multidimensional arrays are handled in Java. Allocating arrays this way imposes some inefficiencies, but gains greater flexibility. For example, the rows can be different sizes, and unused rows can be left unallocated. The cost model for this organization still guides the programmer toward solutions that operate sequentially across rows.

All the approaches for array allocation can be generalized for arrays of higher dimensions as well. There are two natural ways to visit all the elements of an n-dimensional array. You can vary the rightmost subscripts fastest, like this:

```
for each i0
   for each i1
      ...
      for each i_{n-2}
         for each i_{n-1}
            access A[i0][i1]...[i_{n-2}][i_{n-1}]
```

Or you can vary the leftmost subscripts fastest, like this:

```
for each i_{n-1}
   for each i_{n-2}
      ...
      for each i1
         for each i0
            access A[i0][i1]...[i_{n-2}][i_{n-1}]
```

When the array elements are stored in a single block, in the first order given above, that is row-major order. (Row-major order is also called odometer order, which makes more sense for higher-dimensional arrays.) When the array elements are stored in a single block, in the second order given above, that is column-major order. An n-dimensional array can also be implemented as a one-dimensional array of pointers to n-1 dimensional arrays. In any event, the same basic cost model still applies: experienced programmers try to access array elements in the order in which they are stored in memory.

## 21.6 Spurious Cost Models

Here is a C program that calls a function max 100,000,000 times:

```c
int max(int i, int j) {
    return i>j?i:j;
}

int main() {
    int i,j;
    double sum = 0.0;
    for (i=0; i<10000; i++) {
        for (j=0; j<10000; j++) {
            sum += max(i,j);
        }
    }
    printf("%d\n", sum);
}
```

If the line that makes the function call, sum += max(i,j), is replaced with a direct computation, sum += (i>j?i:j), how much faster will the program be?

The proposed change replaces a function call with the body of the called function (an optimization called inlining). Sometimes this is a good idea, because of the overhead involved in making a function call. The language system must jump to the called function and set up an activation record for it. When the function returns, it must clean up the activation record and return to the caller. For functions of any significant length this overhead is much smaller than the cost of executing the function body, and so not worth worrying about. But a call of a really simple function like max might spend more time on overhead than it does actually executing the function body. Since this program does almost nothing but call max over and over, it might well be something like twice as fast with the proposed change.

This is a little cost model for function calls that many programmers carry around. It guides them toward solutions that use inline code instead of function calls for short functions. (In C it also guides programmers toward solutions that use macros instead of function calls.) It is just another piece of the cost-model knowledge that experienced programmers use.

Unfortunately, this particular cost model is often wrong, because any respectable C compiler can perform inlining automatically. A compiler might have various optimization options; on Unix systems, the current version of the GNU C compiler does inlining for small functions when the -O2 optimization flag is set. But most modern C compilers are capable of making this optimization automatically. With
