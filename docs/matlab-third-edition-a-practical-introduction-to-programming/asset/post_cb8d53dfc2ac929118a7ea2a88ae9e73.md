
## 12.2 SET OPERATIONS

MATLAB has several built-in functions that perform set operations on vectors. These include union, intersect, unique, setdiff, and setxor. All of these functions can be useful when working with data sets. By default, in earlier versions of MATLAB, all returned vectors were sorted from lowest to highest (ascending order). Beginning with MATLAB Version 7.14 (R2012a), however, these set functions provide the option of having the results in sorted order or in the original order. Additionally, there are two “is” functions that work on sets: ismember and issorted.

For example, given the following vectors:

```matlab
>> v1 = 6:-1:2
v1 =
 6  5  4  3  2
>> v2 = 1:2:7
v2 =
 1  3  5  7
```

the union function returns a vector that contains all of the values from the two input argument vectors, without repeating any.

```matlab
>> union(v1,v2)
ans =
 1  2  3  4  5  6  7
```

By default, the result is in sorted order, so passing the arguments in the reverse order would not affect the result. This is the same as calling the function as:

```matlab
>> union(v1,v2, 'sorted')
```

If, instead, the string 'stable' is passed to the function, the result would be in the original order; this means that the order of the arguments would affect the result.

```matlab
>> union(v1,v2,'stable')
ans =
 6  5  4  3  2  1  7
>> union(v2,v1,'stable')
ans =
 1  3  5  7  6  4  2
```

The intersect function instead returns all of the values that can be found in both of the two input argument vectors.

```matlab
>> intersect(v1,v2)
ans =
 3  5
```

The setdiff function receives two vectors as input arguments, and returns a vector consisting of all of the values that are contained in the first vector argument but not the second. Therefore, the result that is returned (not just the order) will depend on the order of the two input arguments.

```matlab
>> setdiff(v1,v2)
ans =
 2   4   6
```

```matlab
>> setdiff(v2,v1)
ans =
 1   7
```

The function setxor receives two vectors as input arguments, and returns a vector consisting of all of the values from the two vectors that are not in the intersection of these two vectors. In other words, it is the union of the two vectors obtained using setdiff when passing the vectors in different orders, as seen before.

```matlab
>> setxor(v1,v2)
ans =
 1   2   4   6   7
```

```matlab
>> union(setdiff(v1,v2), setdiff(v2,v1))
ans =
 1   2   4   6   7
```

The function unique returns all of the unique values from a set argument:

```matlab
>> v3 = [1:5 3:6]
v3 =
 1   2   3   4   5   3   4   5   6
```

```matlab
>> unique(v3)
ans =
 1   2   3   4   5   6
```

All of these functions – union, intersect, unique, setdiff, and setxor – can be called with ‘stable’ to have the result returned in the order given by the original vector(s).

Many of the set functions return result vectors that can be used to index into the original vectors as optional output arguments. However, be careful with this: the resulting index vectors will be changed in a future version of MATLAB (one change is that they will be returned as column vectors).

For example, the two vectors v1 and v2 were defined previously as:

```matlab
>> v1
v1 =
 6   5   4   3   2
```

```matlab
>> v2
v2 =
 1   3   5   7
```

The intersect function returns, in addition to the vector containing the values in the intersection of v1 and v2, an index vector into v2 such that outvec is the same as v1(index1) and also v2(index2).

```matlab
>> [outvec, index1, index2] = intersect(v1,v2)
outvec =
 3
 5

index1 =
 4
 2

index2 =
 2
 3
```

Using these vectors to index into v1 and v2 will return the values from the intersection. For example, this expression returns the second and fourth elements of v1 (it puts them in ascending order):

```matlab
>> v1(index1)
ans =
 3
 5
```

This returns the second and third elements of v2:

```matlab
>> v2(index2)
ans =
 3
 5
```

The function ismember receives two vectors as input arguments, and returns a logical vector that is the same length as the first argument, containing logical 1 for true if the element in the first vector is also in the second, or logical 0 for false if not. The order of the arguments matters for this function.

```matlab
>> v1
v1 =
 6  5  4  3  2

>> v2
v2 =
 1  3  5  7
```

```matlab
>> ismember(v1,v2)
ans =
 0  1  0  1  0
```

```matlab
>> ismember(v2,v1)
ans =
 0  1  1  0
```

Using the result from the ismember function as an index into the first vector argument will return the same values as the intersect function (although not necessarily sorted).

```matlab
>> logv = ismember(v1,v2)
logv =
 0  1  0  1  0

>> v1(logv)
ans =
 5  3

>> logv = ismember(v2,v1)
logv =
 0  1  1  0

>> v2(logv)
ans =
 3  5
```

The issorted function will return logical 1 for true if the argument is sorted in ascending order (lowest to highest), or logical 0 for false if not.

```matlab
>> v3 = [1:5 3:6]
v3 =
 1  2  3  4  5  3  4  5  6
```

```matlab
>> issorted(v3)
ans =
 0
```

```matlab
>> issorted(v2)
ans =
 1
```

## PRACTICE 12.3

Create two vector variables vec1 and vec2 that contain five random integers, each in the range from 1 to 20. Do each of the following operations by hand first and then check in MATLAB (if you have one of the latest versions, do this with both stable and sorted):

- union
- intersection
- setdiff
- setxor
- unique (for each)

## 12.3 SORTING

Sorting is the process of putting a list in order — either descending (highest to lowest) or ascending (lowest to highest) order. For example, here is a list of n integers, visualized as a column vector.

| 1 | 85 |
| 2 | 70 |
| 3 | 100 |
| 4 | 95 |
| 5 | 80 |
| 6 | 91 |

What is desired is to sort this in ascending order in place – by rearranging this vector, not creating another. The following is one basic algorithm.

- Look through the vector to find the smallest number and then put it in the first element in the vector. How? By exchanging it with the number currently in the first element.

- Then, scan the rest of the vector (from the second element down) looking for the next smallest (or the smallest in the rest of the vector). When found, put it in the first element of the rest of the vector (again, by exchanging).

- Continue doing this for the rest of the vector. Once the next-to-last number has been placed in the correct location in the vector, the last number, by default, has been as well.

What is important in each pass through the vector is not knowing what the smallest value is, but *where* it is so the elements to be exchanged are known.

This table shows the progression. The left column shows the original vector. The second column (from the left) shows that the smallest number, the 70, is now in the first element in the vector. It was put there by exchanging with what had been in the first element, 85. This continues element-by-element, until the vector has been sorted.

| 85 | 70 | 70 | 70 | 70 | 70 |
| 70 | 85 | 80 | 80 | 80 | 80 |
| 100 | 100 | 100 | 85 | 85 | 85 |
| 95 | 95 | 95 | 95 | 91 | 91 |
| 80 | 80 | 85 | 100 | 100 | 95 |
| 91 | 91 | 91 | 91 | 95 | 100 |

This is called the *selection sort*; it is one of many different sorting algorithms.

### THE PROGRAMMING CONCEPT

The following function implements the selection sort to sort a vector:

```matlab
mysort.m
function outv = mysort(vec)
% mysort sorts a vector using the selection sort
% Format: mysort(vector)

% Loop through the elements in the vector to end-1
for i = 1:length(vec)-1
    indlow = i; % stores the index of the smallest
    % Find where the smallest number is
    % in the rest of the vector
    for j=i+1:length(vec)
        if vec(j) < vec(indlow)
            indlow = j;
        end
    end
    % Exchange elements
    temp = vec(i);
    vec(i) = vec(indlow);
    vec(indlow) = temp;
end
outv = vec;
end
```

```matlab
>> vec = [85 70 100 95 80 91];
>> vec = mysort(vec)
vec =
   70   80   85   91   95  100
```

### THE EFFICIENT METHOD

MATLAB has a built-in function, sort, that will sort a vector in ascending order:

```matlab
>> vec = [85 70 100 95 80 91];
>> vec = sort(vec)
vec =
   70   80   85   91   95  100
```

Descending order can also be specified. For example,

```matlab
>> sort(vec,'descend')
ans =
  100   95   91   85   80   70
```
