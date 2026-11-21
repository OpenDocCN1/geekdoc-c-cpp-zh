For example, for the previous time and temperature vectors:

```
>> x = 2:6;
x =
  2  6  67  71  63 ];
>> y = [65 67 72 71 63 ];
```

The interp1 function could be used to interpolate between the points, for example,

```
>> interp1(x,y,3.5)
ans =
  69.5000

>> interp1(x,y,2.5)
ans =
  66
```

To extrapolate using the linear interpolation method, which is the default, the strings 'linear' and 'extrap' would also be passed.

```
>> interp1(x,y,1,'linear','extrap')
ans =
  63

>> interp1(x,y,7,'linear','extrap')
ans =
  55
```

# 15.2 COMPLEX NUMBERS

A complex number is generally written in the form
z = a + bi

where a is called the real part of the number z, b is the imaginary part of z, and i is \(\sqrt{-1}\).

We have seen that in MATLAB both i and j are built-in functions that return \(\sqrt{-1}\) (so, they can be thought of as built-in constants). Complex numbers can be created using i or j, such as "5 + 2i" or "3 - 4j". The multiplication operator is not required between the value the imaginary part and the constant i or j.

> **Note**
> This is the way mathematicians usually write a complex number; in engineering it is often written as a + bj, where j = \(\sqrt{-1}\). A complex number is purely imaginary if it is of the form a = bi (in other words, it a is 0).

# QUICK QUESTION!

Is the value of the expression "3i" the same as "3 * i"?

Answer: It depends on whether i has been used as a variable name or not. If i has been used as a variable (eg. an iterator variable in a for loop), then the expression "3 * i" will use the defined value for the variable, and the result will not be a complex number. Therefore, it is a good idea when working with complex numbers to use ii or jj rather than just i or j. The expressions ii and jj always result in a complex number, regardless of whether i and j have been used as variables.

```
>> i = 5;
>> i
i =
  5
>> 1i
ans =
  0 + 1.0000i
```