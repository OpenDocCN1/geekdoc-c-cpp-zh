# THE PROGRAMMING CONCEPT

For example, to print all of the costs, a for loop could be used:

```
>> for i=1:3
fprintf('%f\n',packages(i).cost)
end
19.990000
5.990000
11.110000
```

# THE EFFICIENT METHOD

However, fprintf would do this automatically in MATLAB:

```
>> fprintf('%f\n',packages.cost)
19.990000
5.990000
11.110000
```

Using the dot operator in this manner to refer to all values of a field would result in the values being stored successively in the default variable ans since this method results in a comma-separated list:

```
>> packages.cost
ans =
19.9900

ans =
5.9900

ans =
11.1100
```

However, the values can all be stored in a vector:

```
>> pc = [packages.cost]
pc =
19.9900 5.9900 11.1100
```

Using this method, MATLAB allows the use of functions on all of the same fields within a vector of structures. For example, to sum all three cost fields, the vector of cost fields is passed to the sum function:

```
>> sum([packages.cost])
ans =
37.0900
```