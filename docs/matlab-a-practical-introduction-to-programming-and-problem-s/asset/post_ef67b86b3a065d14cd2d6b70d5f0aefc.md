
Passing the handle to the cos function instead would graph cosine instead of sine:

```
>> fnfnexamp(@cos)
```

We could also pass the handle of any user-defined or anonymous function to the fplot function.

There is also a built-in function str2func that will convert a string to a function handle. A string containing the name of a function could be passed as an input argument, and then converted to a function handle.

```
fstrfn2.m
function fstrfn2(funstr)
% fstrfn2 receives the name of a function as a string
% it converts this to a function handle and
% then plots the function of x (which is 1:25:6)
% Format: fstrfn2(function name as string)
x = 1:.25:6;
funn = str2func(funstr) ;
y = funn(x);
plot(x,y,'ko')
xlabel(' x ')
ylabel(' f(x) ')
title(funstr)
end
```

This would be called by passing a string to the function, and would create the same plot:

```
>> fstrfn2('sin')
```

## PRACTICE 10.2

Write a function that will receive as input arguments an x vector and a function handle, and will create a vector y that is the function of x (whichever function handle is passed) and will also plot the data from the x and y vectors with the function name in the title.

MATLAB has some built-in function functions. One built-in function function is fplot, which plots a function between limits that are specified. The form of the call to fplot is

```
fplot(fnhandle, [xmin xmax] )
```

For example, to pass the sin function to fplot one would pass its handle (see Figure 10.2 for the result):

```
>> fplot(@sin, [-pi pi])
```

The fplot function is a nice shortcut—it is not necessary to create x and y vectors, and it plots a continuous curve rather than discrete points.

![](img/bc8d48fdf2085fada03ec857f02d9145_317_0.png)

FIGURE 10.2 Plot of sin created using fplot

The function feval will evaluate a function handle and execute the function for the specified argument. For example, the following is equivalent to sin(3.2):
>> feval(@sin, 3.2)
ans = -0.0584

## 10.3 VARIABLE NUMBERS OF ARGUMENTS

The functions that we've written thus far contain a fixed number of input and output arguments. For example, in the following function that we have defined previously, there is one input argument and two output arguments:

```
areacirc.m
function [area, circum] = areacirc(rad)
% areacirc returns the area and
% the circumference of a circle
% Format: areacirc(radius)
area = pi * rad .* rad;
circum = 2 * pi * rad;
end
```

However, this is not always the case. It is possible to have a variable number of arguments, both input and output arguments. A built-in cell array varargin can be used to store a variable number of input arguments and a built-in cell array varargout can be used to store a variable number of output arguments. These are cell arrays because the arguments could be different types, and only cell arrays can store different kinds of values in the various elements. The function nargin returns the number of input arguments that were passed to the function, and the function nargout determines how many output arguments are expected to be returned from a function.

### 10.3.1 Variable number of input arguments

For example, the following function areafori has a variable number of input arguments, either one or two. The name of the function stands for “area, feet or inches.” If only one argument is passed to the function, it represents the radius in feet. If two arguments are passed, the second can be a character ‘i’ indicating that the result should be in inches (for any other character, the default of feet is assumed).

The function uses the built-in cell array varargin, which stores any number of input arguments. The function nargin returns the number of input arguments that were passed to the function. In this case, the radius is the first argument passed so it is stored in the first element in varargin. If a second argument is passed (if nargin is 2), it is a character that specifies the units.

```
function area = areafori(varargin)
% areafori returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')

n = nargin; % number of input arguments
radius = varargin{1}; % Given in feet by default

if n == 2
    unit = varargin{2};
    if unit == 'i' % if inches is specified, convert the radius
        radius = radius * 12;
    end
end

area = pi * radius .^ 2;
end
```

> Note Curly braces are used to refer to the elements in the cell array varargin.

Some examples of calling this function follow:

```
>> areafori(3)
ans =
   28.2743

>> areafori(1,'i')
ans =
   452.3893
```

In this case, it was assumed that the radius will always be passed to the function. The function header can therefore be modified to indicate that the radius will be passed, and then a variable number of remaining input arguments (either none or one):

```
function area = areafori2(radius, varargin)
% areafori2 returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')
n = nargin; % number of input arguments

if n == 2
   unit = varargin{1} ;
   % If inches is specified, convert the radius
   if unit == 'i'
      radius = radius * 12;
   end
end
area = pi* radius .^ 2;
end
```

```
>> areafori2(2,'i')
ans =
   452.3893

>> areafori2(3)
ans =
   28.2743
```

Note that nargin returns the total number of input arguments, not just the number of arguments in the cell array varargin.

There are basically two formats for the function header with a variable number of input arguments. For a function with one output argument, the options are:

```
function outarg = fname(varargin)

function outarg = fname(input arguments, varargin)
```

Either some input arguments are built into the function header, and varargin stores anything else that is passed, or all of the input arguments go into varargin.

## PRACTICE 10.3

The sum of a geometric series is given by
1 + r + r^2 + r^3 + r^4 + ... + r^n

Write a function called geosum that will receive a value for r and calculate and return the sum of the geometric series. If a second argument is passed to the function, it is the value of n; otherwise, the function generates a random integer for n (in the range from 5 to 30). Note that loops are not necessary to accomplish this. The following examples of calls to this function illustrate what the results should be.

```
>> geosum(1.5) % 1 + 1^1 + 1^2 + 1^3 + 1^4 + 1^5
ans =
   6
```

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

### 10.3.2 Variable number of output arguments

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
