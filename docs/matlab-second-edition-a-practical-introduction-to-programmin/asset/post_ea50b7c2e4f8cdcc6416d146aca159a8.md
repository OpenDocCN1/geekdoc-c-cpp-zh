
An outline of what happens when the function is called follows:

```
The function receives 'what does this do'
It breaks it into word = 'what', rest = ' does this do'
Since "rest" is not empty, calls prtwords, passing "rest"
    The function receives ' does this do'
    It breaks it into word = 'does', rest = ' this do'
    Since "rest" is not empty, calls prtwords, passing "rest"
        The function receives ' this do'
        It breaks it into word = 'this', rest = ' do'
        Since "rest" is not empty, calls prtwords, passing "rest"
            The function receives ' do'
            It breaks it into word = 'do', rest = ' '
            "rest" is empty so no recursive call
            Print 'do'
        Print 'this'
    Print 'does'
Print 'what'
```

In this example, the base case is when the rest of the string is empty—in other words, the end of the original sentence has been reached. Every time the function is called, the execution of the function is interrupted by a recursive call to the function, until the base case is reached. When the base case is reached, the entire function can be executed, including printing the word (in the base case, the word "do").

Once that execution of the function is completed, the program returns to the previous version of the function in which the word was "this," and finishes the execution by printing the word “this.” This continues; the versions of the function are finished in the reverse order, so the program ends up printing the words from the sentence in the reverse order.

## PRACTICE 10.4

For the following function,

```
recurfn.m
function outvar = recurfn(num)
% Format: recurfn(number)

if num < 0
    outvar = 4;
else
    outvar = 3 + recurfn(num - 1);
end
end
```

what would be returned by the call to the function recurfn(2,3)? Think about it, and then type in the function and test it.

## SUMMARY

## Common Pitfalls

- Trying to pass just the name of a function to a function function; instead, the function handle must be passed
- Thinking that nargin is the number of elements in varargin (it may be, but not necessarily; nargin is the total number of input arguments)
- Forgetting the base case for a recursive function

## Programming Style Guidelines

- Use anonymous functions whenever the function body consists of just a simple expression.
- Store related anonymous functions together in one MAT-file.
- If some inputs and/or outputs will always be passed to/from a function, use standard input arguments/output arguments for them. Use varargin and varargout only when it is not known ahead of time whether other input/output arguments will be needed.
- Use iteration instead of recursion when possible.

| MATLAB Reserved Words |
|---|
| end (for functions) |

| MATLAB Functions and Commands |
|---|
| func2str | varargin |
| str2func | varargout |
| fplot | nargin |
| feval | nargout |

| MATLAB Operator |
|---|
| handle of anonymous functions @ |

## Exercises

- 1. An approximation for a factorial can be found using Stirling’s formula:

  $n! \approx \sqrt{2\pi n}(\frac{n}{e})^n$

  Write an anonymous function to implement this.

- 2. The velocity of sound in air is 49.2 \sqrt{T} feet per second where T is the air temperature in degrees Rankine. Write an anonymous function that will calculate this. One argument, the air temperature in degrees R, will be passed to the function and it will return the velocity of sound.

- 3. The hyperbolic sine for an argument x is defined as hyperbolicsine(x) = (e^x - e^-x)/2 Write an anonymous function to implement this. Compare yours to the built-in function sinh.

- 4. In special relativity, the Lorentz factor is a number that describes the effect of speed on various physical properties when the speed is significant relative to the speed of light. Mathematically, the Lorentz factor is given as \gamma = \frac{1}{\sqrt{1 - \frac{v^2}{c^2}}} Write an anonymous function gamma that will receive the speed v and calculate the Lorentz factor. Use 3 x 10^8 m/s for the speed of light. c

- 5. Create a set of anonymous functions to do length conversions and store them in a file named lenconv.mat. Call each descriptive name, such as cmtoinch, to convert from centimeters to inches.

- 6. Write a function that will receive data in the form of x and y vectors, and a handle to a plot function, and will produce the plot. For example, a call to the function would look like wsfn(x, y, @bar).

- 7. Write a function plot2fnhand that will receive two function handles as input arguments, and will display in two Figure Windows plots of these functions, with the function names in the titles. The function will create an x vector that ranges from 1 to n (where n is a random integer in the range from 4 to 10). For example, if the function is called as follows: >> plot2fnhand(@sqrt, @exp) and the random integer is 5, the Figure Window 1 would display the sqrt function for x = 1:5, and the second Figure Window would display exp(x) for x = 1:5.

- 8. Write an anonymous function to implement the following quadratic: 3x^2 - 2x + 5. Then, use fplot to plot the function in the range from -6 to 6.

- 9. Use feval as an alternative way to accomplish the following function calls: abs (-4) size (zeros (4)) Use feval twice for the second one!

- 10. There is a built-in function called cellfun that evaluates a function for every element of a cell array. Create a cell array, then call the cellfun function, passing the handle of the length function and the cell array to determine the length of every element in the cell array.

- 11. Write a function that will print a random integer. If no arguments are passed to the function, it will print an integer in the range from 1 to 100. If one argument is passed, it is the max and the integer will be in the range from 1 to max. If two arguments are passed, they represent the min and max, and it will print an integer in the range from min to max.

- 12. The velocity of sound in air is 49.02 \sqrt{T} feet per second where T is the air temperature in degrees Rankine. Write a function to implement this. If just one argument is passed to the function, it is assumed to be the air temperature in degrees Rankine. If, however, two arguments are passed, the two arguments would be first an air temperature and then a character 'F' for Fahrenheit or 'C' for Celsius (so this would then have to be converted to Rankine). Note: Degrees R = Degrees F + 459.67. Degrees F = 9/5 degrees C + 32.

- 13. Write a function `areaperim` that will calculate both the area and perimeter of a polygon. The radius r will be passed as an argument to the function. If a second argument is passed to the function, it represents the number of sides n. If, however, only one argument is passed, the function generates a random value for n (an integer in the range from 3 to 8). For a polygon with n sides inscribed in a circle with a radius of r, the area and perimeter of the polygon can be found by

  a = 1/2 nr^2 sin(2\pi/n). p = 2 \pi r sin(\pi/n)

- 14. Write a function that will receive a variable number of input arguments: the length and width of a rectangle, and possibly also the height of a box that has this rectangle as its base. The function should return the rectangle area if just the length and width are passed, or also if the volume is to be height is also passed.

- 15. Write a function that will receive the radius r of a sphere. It will calculate and return the volume of the sphere (4/3 \pi r^3). If the function call expects two output arguments, the function will also return the surface area (4 \pi r^2).

- 16. A basic unit of data storage is the byte (B). One Byte is equivalent to eight bits. A nibble is equivalent to four bits. Write a function that will receive the number of bytes, and will return the number of bits. If two output arguments are expected, it will also return the number of nibbles.

- 17. Write a function `arcSector` that receives radius and an angle in radians of a circular sector. The function will return the area of the sector and, if two output arguments are used when calling the function, the length of the circular arc of the sector. The area of a sector is given as

  A = 1/2 r^2 \theta

  and the length of a circular arc is given as

  l = r \theta
