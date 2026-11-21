We can therefore think of the call to a function that does not return values as a statement by itself, in that the function call cannot be imbedded in another statement such as an assignment statement or an output statement.

The tasks that are accomplished by functions that do not return any values (e.g., output from an fprintf statement or a plot) are sometimes referred to as side effects. Some standards for commenting functions include putting the side effects in the block comment.

# PRACTICE 6.2

Write a function that receives a vector as an input argument and prints the elements from the vector in a sentence format.

```
>> printveclems([5.9 33 11])
Element 1 is 5.9
Element 2 is 33.0
Element 3 is 11.0
```

# 6.1.3 Functions that return values versus printing

A function that calculates and returns values (through the output arguments) does not normally also print them; that is left to the calling script or function. It is good programming practice to separate these tasks.

If a function just prints a value, rather than returning it, the value cannot be used later in other calculations. For example, here is a function that just prints the circumference of a circle:

```
calccircum.m
function calccircum(radius)
% calccircum displays the circumference of a circle
% but does not return the value
% Format: calccircum(radius)

disp(2 * pi * radius)
end
```

Calling this function prints the circumference, but there is no way to store the value so that it can be used in subsequent calculations:

```
>> calccircum(3.3)
20.7345
```

Since no value is returned by the function, attempting to store the value in a variable would be an error:

```
>> c = calccircum(3.3)
??? Error using ==> calccircum
Too many output arguments.
```