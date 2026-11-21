The function ismember receives two vectors as input arguments, and returns a logical vector that is the same length as the first argument, containing logical 1 for true if the element in the first vector is also in the second, or logical 0 for false if not. The order of the arguments matters for this function.

```
```
>> v1
v1 =
6 5 4 3 2
```
```

```
```
>> v2
v2 =
1 3 5 7
```
```

```
```
>> ismember(v1,v2)
ans =
0 1 0 1 0
```
```

```
```
>> ismember(v2,v1)
ans =
0 1 1 0
```
```

Using the result from the ismember function as an index into the first vector argument will return the same values as the intersect function (although not necessarily sorted).

```
```
>> logv = ismember(v1,v2)
logv =
0 1 0 1 0
```
```

```
```
>> v1(logv)
ans =
5 3
```
```

```
```
>> logv = ismember(v2,v1)
logv =
0 1 1 0
```
```

```
```
>> v2(logv)
ans =
3 5
```
```

The issorted function will return logical 1 for true if the argument is sorted in ascending order (lowest to highest), or logical 0 for false if not.

```
```
>> v3 = [1:5 3:6]
v3 =
1 2 3 4 5 3 4 5 6
```
```