sorted from lowest to highest (ascending order). Additionally, there are two “is” functions that work on sets: ismember and issorted.

For example, given the following vectors:

```
>> v1 = 6:-1:2
 6  5  4  3  2
```

```
>> v2 = 1:2:7
v2 =
 1  3  5  7
```

the union function returns a vector that contains all of the values from the two input argument vectors, without repeating any.

```
>> union(v1,v2)
ans =
 1  2  3  4  5  6  7
```

The intersect function instead returns all of the values that can be found in both of the two input argument vectors.

```
>> intersect(v1,v2)
ans =
 3  5
```

The setdiff function receives two vectors as input arguments, and returns a vector consisting of all of the values that are contained in the first vector argument but not the second. Therefore, the order of the two input arguments is important.

```
>> setdiff(v1,v2)
ans =
 2  4  6
```

```
>> setdiff(v2,v1)
ans =
 1  7
```

The function setxor receives two vectors as input arguments, and returns a vector consisting of all of the values from the two vectors that are not in the intersection of these two vectors. In other words, it is the union of the two vectors obtained using setdiff when passing the vectors in different orders as before.

```
>> setxor(v1,v2)
ans =
 1  2  4  6  7
```

```
>> union(setdiff(v1,v2), setdiff(v2,v1))
ans =
 1  2  4  6  7
```