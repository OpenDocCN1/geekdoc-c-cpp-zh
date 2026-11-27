```
3
>> [r c] = size(mat);
>> mat(r,c)
ans =
3
```

# 41) Create a three-dimensional matrix and get its size.

```
>> mat3d = ones(3,5,2)
mat3d(:,:,1) =
 1     1     1     1     1
 1     1     1     1     1
 1     1     1     1     1
mat3d(:,:,2) =
 1     1     1     1     1
 1     1     1     1     1
 1     1     1     1     1
>> size(mat3d)
ans =
 3     5     2
```

42) The built-in function clock returns a vector that contains 6 elements: the first three are the current date (year, month, day) and the last three represent the current time in hours, minutes, and seconds. The seconds is a real number, but all others are integers. Store the result from clock in a variable called myc. Then, store the first three elements from this variable in a variable today and the last three elements in a variable now. Use the fix function on the vector variable now to get just the integer part of the current time.

```
>> myc = clock
myc =
  1.0e+03 *
  2.0110 0.0070 0.0100 0.0130 0.0520 0.0537
>> today = myc(1:3)
today =
   2011    7   10
>> now = myc(4:end)
now =
  13.0000  52.0000  53.6860
>> fix(now)
ans =
   13   52   53
```

# Chapter 2: Introduction to MATLAB Programming

# Exercises