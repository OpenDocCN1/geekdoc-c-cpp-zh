The intersect function returns, in addition to the vector containing the values in the intersection of v1 and v2, an index vector into v2 such that outvec is the same as v1(index1) and also v2(index2).

```
```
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
```

Using these vectors to index into v1 and v2 will return the values from the intersection. For example, this expression returns the second and fourth elements of v1 (it puts them in ascending order):

```
```
>> v1(index1)
ans =
 3
 5
```
```

This returns the second and third elements of v2:

```
```
>> v2(index2)
ans =
 3
 5
```
```

The function ismember receives two vectors as input arguments, and returns a logical vector that is the same length as the first argument, containing logical 1 for true if the element in the first vector is also in the second, or logical 0 for false if not. The order of the arguments matters for this function.

```
```
>> v1
v1 =
 6  5  4  3  2

>> v2
v2 =
 1  3  5  7
```
```

```
```
>> ismember(v1,v2)
ans =
 0  1  0  1  0
```
```

```
```
>> ismember(v2,v1)
ans =
 0  1  1  0
```
```

Using the result from the ismember function as an index into the first vector argument will return the same values as the intersect function (although not necessarily sorted).