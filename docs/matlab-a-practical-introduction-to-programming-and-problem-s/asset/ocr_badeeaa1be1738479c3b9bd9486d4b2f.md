The function uses the built-in cell array varargin, which stores any number of input arguments. The function nargin returns the number of input arguments that were passed to the function. In this case, the radius is the first argument passed so it is stored in the first element in varargin. If a second argument is passed (if nargin is 2), it is a character that specifies the units.

```
function area = areafori (varargin)
% areafori returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori (radius) or areafori (radius, 'i')

n = nargin; % number of input arguments
radius = varargin(1); % Given in feet by default

if n == 2
    unit = varargin(2);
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
```