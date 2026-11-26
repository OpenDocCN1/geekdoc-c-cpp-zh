compute anything to access the current element of the array *pd. We also introduced an auxiliary variable lastpd to avoid computing 100 times the addition data + 100 in the condition to exit the for cycle on line 4.

```
1 double data[100], *sp, *lastpd;
2 ... omitted code ...
3 lastpd = data + 100;
4 for (pd = data; pd < lastpd; pd++) {
5   if (*pd < 0.) {
6     printf("Negative value found %f \\n", *pd);
7   }
8 }
*
```

# Listing 6.9 Accessing an array with pointers.

In conclusion, it is preferable to perform sequential operations on an array, particularly long ones, by means of pointers to the array, rather than explicit indexes of the array. The price we pay for this greater efficiency is that the code in Listing 6.9 is less clear and, in general, the use of pointers is more prone to programming errors.

# 6.5 Multidimensional arrays and pointers

In Section 5.3 we studied multidimensional arrays. Let us now show at how to access these arrays with pointers. Recall that an array with two indexes a[4][7] (for instance of the double type) fills 4 x 7 contiguous memory locations. Therefore, in some way, we could consider it as a one-dimensional array of length 28. The order of the array elements in the memory is such that the leftmost index of a multidimensional array grows more slowly, similar to how the digits of a car odometer change. Thus, in the memory, after the element a[0][0] we have a[0][1], next a[0][2] and so on. From the operator priority viewpoint, the operator [appearing twice in a two-dimensional array, is evaluated as always from left to right. We can think of the array a[4][7] as a 4 elements array a[4], whose elements are, in turn, a 7 elements array. In this viewpoint, the name a or also a[0] is a pointer to the first element of the two-dimensional array, i.e., to the first subarray of length 7; thus a + 1 or a[1] points to the second subarray of length 7 and so on. Figure 6.1 shows this in a diagrammatic way. The expression *(a + 1) is equal to the content of the memory location to which a + 1 points. This location contains the address of the second subarray. Thus *(a + 1) is not an array element, but another