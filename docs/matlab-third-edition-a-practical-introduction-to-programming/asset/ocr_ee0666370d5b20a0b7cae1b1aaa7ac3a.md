Given this function:

```
partsfn.m
function out = file2fn(fhan,vec)
out = fhan(vec);
end
```

What would be displayed by the following?

```
for i = 1:length(Parts)
    disp(partsfn(@min, Parts(i,:radii)))
    disp(partsfn(@max, Parts(i,:radii)))
end
```

+   12. Write a function that will print a random integer. If no arguments are passed to the function, it will print an integer in the inclusive range from 1 to 100. If one argument is passed, it is the max and the integer will be in the inclusive range from 1 to max. If two arguments are passed, they represent the min and max, and it will print an integer in the inclusive range from min to max.

+   13. Write a function numbers that will create a matrix in which every element stores the same number n. Either two or three arguments will be passed to the function. The first argument will always be the number n. If there are two arguments, the second will be the size of the resulting square (n x n) matrix. If there are three arguments, the second and third will be the number of rows and columns of the resulting matrix.

+   14. The overall electrical resistance of n resistors in parallel is given as:
+   
+   $$R_T = \left(\frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} + \dots + \frac{1}{R_n}\right)^{-1}$$
+   
+   Write a function Req that will receive a variable number of resistance values and will return the equivalent electrical resistance of the resistor network.

+   15. The velocity of sound in air is 49.02 \sqrt{T} feet per second where T is the air temperature in degrees Rankine. Write a function to implement this. If just one argument is passed to the function, it is assumed to be the air temperature in degrees Rankine. If however, two arguments are passed, the two arguments would be first an air temperature and then a character 'f' for Fahrenheit or 'c' for Celsius (so this would then have to be converted to Rankine). Note that degrees R = degrees F + 459.67. Degrees F = 9/5 degrees C + 32.

+   16. A script ftocmenu uses the menu function to ask the user to choose between output to the screen and to a file. The output is a list of temperature conversions, converting from Fahrenheit to Celsius for values of F ranging from 32 to 62 in steps of 10. If the user chooses File, the script opens a file for writing, calls a function tempcon that writes the results to a file (passing the file identifier), and closes the file. Otherwise, it calls the function tempcon, passing no arguments, which writes to the screen. In either case, the function tempcon is called by the script. If the file