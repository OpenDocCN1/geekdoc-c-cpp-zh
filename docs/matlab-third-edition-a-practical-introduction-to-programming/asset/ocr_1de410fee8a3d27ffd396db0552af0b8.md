To create a vector or matrix of all logical 1s or 0s, the functions true and false can be used.

```
>> false(2)
ans -
 0     0
 0     0
>> true(1,5)
ans -
 1     1     1     1     1
```

The functions true and false and are faster and manage memory more efficiently than using logical with zeros or ones.

# ## 2.5.2 Logical Built-in Functions

There are built-in functions in MATLAB, which are useful in conjunction with logical vectors or matrices; two of these are the functions any and all. The function any returns logical true if any element in a vector represents true, and false if not. The function all returns logical true only if all elements represent true. Here are some examples.

```
>> any(isg)
ans -
 1
>> all(true(1,3))
ans -
 1
```

For the following variable vec2, some, but not all, elements are true; consequently, any returns true but all returns false.

```
>> vec2 = logical([1 0 1])
vec2 =
 1     0     1
>> any(vec2)
ans -
 1
>> all(vec2)
ans -
 0
```

The function find returns the indices of a vector that meet given criteria. For example, to find all of the elements in a vector that are greater than 5: