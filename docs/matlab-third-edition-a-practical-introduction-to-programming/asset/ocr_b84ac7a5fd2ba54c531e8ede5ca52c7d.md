# THE PROGRAMMING CONCEPT

To calculate the trace of a square matrix, only one loop is necessary as the only elements in the matrix we are referring to have subscript (i, i). So, once the size has been determined, the loop variable can iterate from 1 through the number of rows or from 1 through the number of columns (it doesn't matter which, as they have the same value). The following function calculates the trace of a square matrix or an empty vector if the matrix argument is not square.

```
mytrace.m

function outsum = mytrace(nymat)
% mytrace calculates the trace of a square matrix
% or an empty vector if the matrix is not square
% format: mytrace(matrix)

[r, c] = size(nymat);
if r ~= c
    outsum = [];
else
    outsum = 0;
    for i = 1:r
        outsum = outsum + nymat(i,i);
    end
end
end
```

```
>> mymat = reshape(1:16,4,4)'
mymat =
     1     2     3     4
     5     6     7     8
     9    10    11    12
    13    14    15    16
>> mytrace(mymat)
ans =
    34
```

# THE EFFICIENT METHOD

In MATLAB, there is a built-in function **trace** to calculate the trace of a square matrix:

```
>> trace(mymat)
ans =
   34
```