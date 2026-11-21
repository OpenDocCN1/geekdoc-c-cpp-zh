# THE EFFICIENT METHOD

In MATLAB, this can be accomplished automatically by simply using the relational operator >.

```
```matlab
>> isg = vec > 5
isg =
  0  1  0  0  1  1
```
```

Note that using the relational operator creates a vector consisting of all logical true or false values. Although the current example is a vector of ones and zeros, and numerical operations can be done on the vector isg—its type is logical rather than double.

```
```matlab
>> dombres = isg + 5
ans =
  5  6  5  5  6  6
```
```

| Name | Size | Bytes | Class |
| :--- | :--- | :--- | :--- |
| dombres | 1x6 | 48 | double array |
| isg | 1x6 | 6 | logical array |
| vec | 1x6 | 48 | double array |

To determine how many of the elements in the vector vec were greater than 5, the sum function could be used on the resulting vector isg:

```
```matlab
>> sum(isg)
ans =
  3
```
```

What we have done is to create a logical vector isg. This logical vector can be used to index into the original vector. For example, if only the elements from the vector that are greater than 5 are desired:

```
```matlab
>> vec(isg)
ans =
  9  6  11
```
```

This is called logical indexing. Only the elements from vec for which the corresponding element in the logical vector isg is logical true are returned.

# QUICK QUESTION!

Why doesn't the following work?
>> vec([0 1 0 0 1 1])
??? Subscript indices must either be real positive integers or logicals.

Answer: The difference between the vector in this example and isg is that isg is a vector of logicals (logical 1s and 0s), whereas [0 1 0 0 1 1] by default is a vector of double values. Only logical 1s and 0s can be used to index into a vector.