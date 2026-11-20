```
<< 6
```

So what's the difference between putting the ++ operator before or after the variable? The main difference is the value that is returned by the operation. Both operations increase the value of the points variable by 1, but points++ will return the original value then increase it by 1, whereas ++points will increase the value by 1, then return the new value:

```
points++; // will return 6, then increase points to 7
<< 6
++points; // will increase points to 8, then return it
<< 8
```

There is also a -- operator that works in the same way:

```
points--; // returns 8, but has decreased points to 7
<< 8
--points; // decreases points to 6, then returns that value
<< 6
```

# Infinity

Infinity is a special error value in JavaScript that is used to represent any number that is too big for the language to deal with. The biggest number that JavaScript can handle is 1.7976931348623157e+308:

```
1e308; // 1 with 308 zeroes!
<< 1e308
2e308; // too big!
<< Infinity
```