![](bbox=[0.28, 0.1, 0.72, 0.24])

Figure 4.3 | Contents of arrays if the number of initializers is less than their size

# 4.3.2 Usage of Single-dimensional Array

The elements of a single-dimensional array can be accessed by using a subscript operator (i.e. []) and a subscript. The important points about the usage of single-dimensional arrays are as follows:

+   1. For accessing the elements of a one-dimensional array, the general form of expression is E1[E2], where E1 and E2 are sub-expressions and [] is the subscript operator. One of the sub-expressions E1 or E2 must be of an array type or a pointer type and the other sub-expression must be of an integral type.
+   
+   2. The sub-expression of the integral type (i.e. the subscript) must evaluate to a value greater than or equal to 0.
+   
+   3. The array subscript in C starts with 0, i.e. the subscript of the first element of an array is 0. Thus, if the size of an array is n, the valid subscripts are from 0 to n-1. However, if the array index greater than n-1 is used while accessing an element of the array, there will be no compilation error. This is due to the fact that C language does not provide compile time or run-time array index out-of-bound check. However, using an out-of-bound index may lead to run-time error or exceptions. Thus, care must be taken to ensure that the array indices are within bounds, i.e. from 0 to n-1.

> An array type is one of the derived data types. It is said to be derived from an element type and if the element type is T (where T is a generic term and can be int, float, char or any other type), the array type is called 'array of T's. The construction of an array type from an element type is called 'array type derivation'. Consider the declaration statement int array[5]; the array type derived from an element type int is int[5].

> Forward Reference: Refer Question numbers 17 and 42 and their answers.

The code snippet in Program 4-3 illustrates the use of a singe-dimensional array.