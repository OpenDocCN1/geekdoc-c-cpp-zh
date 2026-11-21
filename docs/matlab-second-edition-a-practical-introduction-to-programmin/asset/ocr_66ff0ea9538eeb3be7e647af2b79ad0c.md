```
else
    outvec(i) = 0;
end
end
```

# THE EFFICIENT METHOD

```
testvecgtni1.m
function outvec = testvecgtni(vec,n)
% testvecgtni tests whether elements in vector
% are greater than n or not with no loop
% Format: testvecgtni1(vector, n)
outvec = vec > n;
```

# 5.4.1 Logical built-in functions

There are built-in functions in MATLAB that are useful in conjunction with logical vectors or matrices; two of these are the functions any and all. The function any returns logical true if any element in a vector is nonzero, and false if not. The function returns logical true only if all elements are nonzero. Here are some examples. For the variable vec1, all elements are nonzero, so both any and all return true. (Recall that any nonzero value can be used to represent the concept of true, not just logical 1.)

```
>> vec1 = [1 3 1 2];
>> any(vec1)
ans =
     1
```

```
>> all(vec1)
ans =
     1
```

For vec2, some but not all elements are nonzero; consequently, any returns true but all returns false.

```
>> vec2 = [1 1 0 1]
vec2 =
     1     1     0     1
```