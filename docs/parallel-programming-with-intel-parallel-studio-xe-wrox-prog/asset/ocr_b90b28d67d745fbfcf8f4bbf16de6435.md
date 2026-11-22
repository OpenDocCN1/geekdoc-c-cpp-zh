# LISTING 1-2: An example of using Cilk keywords and array notations

```
1: #include <cilk/cilk.h>
2: __declspec (vector) double ef_add (double x, double y) (
3: return x + y;
4: }
5: int main ()
6: {
7: double a[5];
8: double b[] = {1,2,3,4,5};
9: double c[] = {6,7,8,9,10};
10:
11: // apply function to whole array
12: a[:] = ef_add(b[:], c[:]);
13:
14: a[:] = 0;
15: int n = 2;
16: int s = 1;
17: // apply function to a sub range
18: a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);
19:
20: a[:] = 0;
21: // apply function in parallel
22: cilk_for (int j = 0; j < n; ++j)
23: {
24: a[j] = ef_add(b[j], c[j]);
25: }
26: }
```

code snippet Chapter1/v1-2.cpp

Three arrays (a, b, and c), which are declared outside this code snippet, are arrays of doubles. The ef_add function is applied to array a in three different ways:

+   To a whole array — Line 12 is an example of applying the function ef_add to complete arrays. Each element of array b is added to each element of array c, with the results written into each element of array a.
+   
+   a[:] = ef_add(b[:], c[:]);

+   To part of an array — Line 18 is an example of applying the function ef_add on part of an array. The calculation is applied on a subrange of the arrays, with n being the length of operation and s being the stride value:
+   
+   a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);

+   In parallel — Lines 22 to 25 present an example of loop-based parallelism. The cilk_for construct load-balances the loop iterations between the numbers of workers available. Lines 14 and 20 set all the values in the array a to zero.
+   
+   cilk_for (int j = 0; j < n; ++j)
+   {
+   a[j] = ef_add(b[j], c[j]);
+   }