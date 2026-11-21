consists of the inner loop and printing a newline character, so there is a separation between the actions of the outer loop:

```
>> printloopvars
i=1. j=1
i=1. j=2
i=2. j=1
i=2. j=2
i=3. j=1
i=3. j=2
```

Now, instead of just printing the loop variables, we can use them to produce a multiplication table, by multiplying the values of the loop variables.

The following function *multtable* calculates and returns a matrix which is a multiplication table. Two arguments are passed to the function, which are the number of rows and columns for this matrix.

```
multtable.m
function outmat = multtable(rows, columns)
% multtable returns a matrix which is a
% multiplication table
% Function: multtable(nRows, nColumns)
% Preallocate the matrix
outmat = zeros(rows,columns);
for i = 1:rows
    for j = 1:columns
        outmat(i,j) = i * j;
    end
end
end
```

In the following example of calling this function, the resulting matrix has three rows and five columns:

```
>> multtable(3,5)
ans =
 1  2  3  4  5
 2  4  6  8 10
 3  6  9 12 15
```

Note that this is a function that returns a matrix. It preallocates the matrix to zeros and then replaces each element. As the number of rows and columns are known, **for** loops are used. The outer loop loops over the rows and the inner loop loops over the columns. The action of the nested loop calculates i * j for