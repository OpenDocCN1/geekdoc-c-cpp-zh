# QUICK QUESTION!—CONT'D

```
matcolsum.m
function outsum = matcolsum(mat)
% matcolsum finds the sum of every column in a matrix
% Returns a vector of the column sums
% Format: matcolsum(matrix)
[row col] = size(mat);

% Preallocate the vector to the number of columns
outsum = zeros(1,col);

% Every column is being summed so the outer loop
% has to be over the columns
for i = 1:col
    % Initialize the running sum to 0 for every column
    runsum = 0;
    for j = 1:row
        runsum = runsum + mat(j,i);
    end
    outsum(i) = runsum;
end
```

Note that the output argument will be a row vector containing the same number of columns as the input argument matrix. Also, since the function is calculating a sum for each column, the runsum variable must be initialized to 0 for every column, so it is initialized inside the outer loop.

```
>> matcolsum(mat)
ans =
     5   9  12
```

Of course, the built-in sum function in MATLAB would accomplish the same thing, as we have already seen.

```
>> mat = [3:5; 2 5 7]
mat =
     3   4   5
     2   5   7
```

# PRACTICE 4.6

Modify the function matcolsum. Create a function matrowsum to calculate and return a vector of all row sums, instead of column sums. For example, calling it and passing the mat variable would result in the following:

```
>> matrowsum(mat)
ans =
     12   14
```