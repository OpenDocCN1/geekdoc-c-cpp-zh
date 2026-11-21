![](bbox=[0.1, 0.12, 0.5, 0.38])

FIGURE 10.2 Plot of sin created using fplot

The function feval will evaluate a function handle and execute the function for the specified argument. For example, the following is equivalent to sin(3.2):

```
>> feval(@sin, 3.2)
ans =
-0.0584
```

# ## 10.3 VARIABLE NUMBERS OF ARGUMENTS

The functions that we've written thus far contain a fixed number of input and output arguments. For example, in the following function that we defined previously, there is one input argument and two output arguments:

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

# ## 10.3.1 Variable number of input arguments

For example, the following function areafori has a variable number of input arguments, either one or two. The name of the function stands for “area, feet or inches.” If only one argument is passed to the function, it represents the radius in feet. If two arguments are passed, the second can be a character ‘i’ indicating that the result should be in inches (for any other character, the default of feet is assumed).