In this case, vowels[0] stores the character 't', vowels[1] stores the character 'b', and so on. We will discuss this further in Sections 8.1 and 8.2.

# EXERCISES FOR SECTION 7.1

Self-Check

+   1. What is the difference in meaning between x3 and x[3]?
+   2. For the declaration
+   int list[8];
+   how many memory cells are allocated for data storage? What type of data can be stored there? How does one refer to the initial array element? To the final array element?
+   3. Declare one array for storing the square roots of the integers from 0 through 10 and a second array for storing the cubes of the same integers.

# 7.2 Array Subscripts

We use a subscript to differentiate between the individual array elements and to specify which array element is to be manipulated. We can use any expression of type int as an array subscript. However, to create a valid reference, the value of this subscript must lie between 0 and one less than the declared size of the array.

# EXAMPLE 7.3

Understanding the distinction between an array subscript value and an array element value is essential. The original array x from Fig. 7.1 follows. The subscripted variable x[i] references a particular element of this array. If i has the value 0, the subscript value is 0, and x[0] is referenced. The value of x[0] in this case is 16.0. If i has the value 2, the subscript value is 2, and the value of x[i] is 6.0. If i has the value 8, the subscript value is 8, and we cannot predict the value of x[i] because the subscript value is out of the allowable range.

| x[0] | x[1] | x[2] | x[3] | x[4] | x[5] | x[6] | x[7] |
|---|---|---|---|---|---|---|---|
| 16.0 | 12.0 | 6.0 | 8.0 | 2.5 | 12.0 | 14.0 | -54.5 |

# EXAMPLE 7.4

Table 7.2 lists some sample statements involving the array x above. The variable i is assumed to be of type int with value 5. Make sure you understand each statement.