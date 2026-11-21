```
>> g = geometer(2,4) % 1 + 2^1 + 2^2 + 2^3 + 2^4
g =
   31

>> geometer(1) % 1 + 1^1 + 1^2 + 1^3 ... ?
ans =
   12
```

Note that in the last example, a random integer was generated for n (which must have been 11). Use the following header for the function, and fill in the rest:

```
function sgs = geometer(r, varargin)
```

# 10.3.2 Variable number of output arguments

A variable number of output arguments can also be specified. For example, one input argument is passed to the following function `typesize`. The function will always return a character specifying whether the input argument was a scalar ('s'), vector ('v'), or matrix ('m'). This character is returned through the output argument `arrtype`.

Additionally, if the input argument was a vector, the function returns the length of the vector, and if the input argument was a matrix, the function returns the number of rows and the number of columns of the matrix. The output argument `varargout` is used, which is a cell array. So, for a vector the length is returned through `varargout`, and for a matrix array both the number of rows and columns are returned through `varargout`.

```
typesize.m
function [arrtype, varargout] = typesize(inputval)
% typesize returns a character 's' for scalar, 'v'
% for vector, or 'm' for matrix input argument
% also returns length of a vector or dimensions of matrix
% Format: typesize(InputArgument)

[r c] = size(inputval);

if r==1 && c==1
    arrtype = 's';
elseif r==1 || c==1
    arrtype = 'v';
    varargout{1} = length(inputval);
else
    arrtype = 'm';
    varargout{1} = r;
    varargout{2} = c;
end
end
```