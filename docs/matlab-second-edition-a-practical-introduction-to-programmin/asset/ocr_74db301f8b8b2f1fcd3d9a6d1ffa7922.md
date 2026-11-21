```
>> issorted(v3)
ans =
0
>> issorted(v2)
ans =
1
>> issorted(v1)
ans =
0
```

In the next section, we will see how to sort a vector.

# PRACTICE 13.2

Create two vector variables vec1 and vec2 that contain seven random integers, each in the range from 1 to 20. Do each of the following operations by hand first, and then check in MATLAB:

+   - union
+   - intersection
+   - setdiff
+   - setxor
+   - unique (for each)

# 13.3 SORTING

Sorting is the process of putting a list in order—either descending (highest to lowest) or ascending (lowest to highest) order. For example, here is a list of n integers, visualized as a column vector.

|   |   |
|---|---|
| 1 | 85 |
| 2 | 70 |
| 3 | 100 |
| 4 | 95 |
| 5 | 80 |
| 6 | 91 |

What is desired is to sort this in ascending order in place—by rearranging this vector, not creating another. The following is one basic algorithm:

+   - Look through the vector to find the smallest number, and then put it in the first element in the vector. How? By exchanging it with the number currently in the first element.