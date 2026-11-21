For example, here is a vector of exam grades:

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| grades | 85 | 70 | 100 | 95 | 80 | 91 |

In ascending order, the lowest grade is in element 2, the next lowest grade is in element 5, and so on. The index vector gives the order for the vector grades.

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| grade_index | 2 | 5 | 1 | 6 | 4 | 3 |

The elements in the index vector are then used as the indices for the original vector. To get the grades vector in ascending order, the indices used would be grades(2), grades(5), and so on. Using the index vector to accomplish this, grades(grade_index(1)) would be the lowest grade, 70, and grades(grade_index(2)) would be the second-lowest grade. In general, grades(grade_index(i)) would be the ith lowest grade.

Note This is a particular type of index vector in which all of the indices of the original vector appear, in the desired order.

To create these in MATLAB:

```
>> grades = [85 70 100 95 80 91];
>> grade_index = [2 5 1 6 4 3];
>> grades(grade_index)
ans =
  70  80  85  91  95 100
```

In general, instead of creating the index vector manually as shown here, the procedure to initialize the index vector is to use a sort function. The following is the algorithm:

+   - initialize the values in the index vector to be the indices 1, 2, 3, ... to the length of the original vector
+   - use any sort algorithm, but compare the elements in the original vector using the index vector to index into it (e.g., using grades(grade_index(i)) as shown previously)
+   - when the sort algorithm calls for exchanging values, exchange the elements in the index vector, not in the original vector.