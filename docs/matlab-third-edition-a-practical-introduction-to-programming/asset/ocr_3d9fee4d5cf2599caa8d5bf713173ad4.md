# PRACTICE 5.8

Modify the function matcolsum. Create a function matrowsum to calculate and return a vector of all of the row sums instead of column sums. For example, calling it and passing the mat variable from the previous Quick Question would result in the following:

```
>> matrowsum(mat)
ans =
12 14
```

# 5.4.2 Vectorizing Loops with Selection Statements

In many applications, it is useful to determine whether numbers in a matrix are positive, zero, or negative.

# THE PROGRAMMING CONCEPT

A function signum follows that will accomplish this:

```
function outmat = signum(mat)
% signum imitates the sign function
% Format: signum(matrix)
[r, c] = size(mat);
for i = 1:r
for j = 1:c
if mat(i,j) > 0
outmat(i,j) = 1;
elseif mat(i,j) == 0
outmat(i,j) = 0;
else
outmat(i,j) = -1;
end
end
end
end
```

Here is an example of using this function:

```
>> mat = [0 4 -3; -1 0 2]
mat =
0 4 -3
-1 0 2
>> signum(mat)
ans =
0 1 -1
-1 0 1
```