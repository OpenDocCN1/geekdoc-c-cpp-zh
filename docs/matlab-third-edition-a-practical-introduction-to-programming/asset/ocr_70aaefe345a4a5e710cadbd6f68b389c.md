As no value is returned by the function, attempting to store the value in a variable would be an error:

```
>> c = calcircum(3.3)
Error using calcircum
Too many output arguments.
```

By contrast, the following function calculates and returns the circumference so that it can be stored and used in other calculations. For example, if the circle is the base of a cylinder and we wish to calculate the surface area of the cylinder, we would need to multiply the result from the calccircum2 function by the height of the cylinder.

```
calccircum2.m
function circle_circum = calccircum2(radius)
% calccircum2 calculates and returns the
% circumference of a circle
% Format: calccircum2(radius)
circle_circum = 2 * pi * radius;
end
```

```
>> circumference = calccircum2(3.3)
circumference =
20.7345
```

```
>> height = 4;
>> surf_area = circumference * height
surf_area =
82.9380
```

# 6.1.4 Passing Arguments to Functions

In all function examples presented thus far, at least one argument was passed in the function call to be the value(s) of the corresponding input argument(s) in the function header. The call-by-value method is the term for this method of passing the values of the arguments to the input arguments in the functions.

In some cases, however, it is not necessary to pass any arguments to the function. Consider, for example, a function that simply prints a random real number with two decimal places:

```
printrand.m
function printrand()
% printrand prints one random number
% Format: printrand or printrand()
fprintf('The random # is %.2f\n',rand)
end
```