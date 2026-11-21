
## Summary

### Common Pitfalls

- Spelling a variable name different ways in different places in a script or function.
- Forgetting to add the second 's' argument to the input function when character input is desired.
- Not using the correct conversion character when printing.
- Confusing fprintf and disp. Remember that only fprintf can format.

### Programming Style Guidelines

- Especially for longer scripts and functions, start by writing an algorithm.
- Use comments to document scripts and functions, as follows:
  - a block of contiguous comments at the top to describe a script
  - a block of contiguous comments under the function header for functions
  - comments throughout any M-file (script or function) to describe each section.
- Make sure that the "H1" comment line has useful information.
- Use your organization's standard style guidelines for block comments.
- Use mnemonic identifier names (names that make sense, e.g., radius instead of x2) for variable names and for file names.
- Make all output easy to read and informative.
- Put a newline character at the end of every string printed by fprintf so that the next output or the prompt appears on the line below.
- Put informative labels on the x and y axes, and a title on all plots.
- Keep functions short – typically no longer than one page in length.
- Suppress the output from all assignment statements in functions and scripts.
- Functions that return a value do not normally print the value; it should simply be returned by the function.
- Use the array operators .*, ./, .\ , and .^ in functions so that the input arguments can be arrays and not just scalars.

| MATLAB Reserved Words |
|---|
| function | end |

| MATLAB Functions and Commands |
|---|
| type | xlabel | clf | grid |
| input | ylabel | figure | bar |
| disp | title | hold | load |
| fprintf | axis | legend | save |
| plot | | | |

| MATLAB Operators | |
|---|---|
| comment % | comment block (%, %) |

## Exercises

- 1. Write a simple script that will calculate the volume of a hollow sphere,
  
  \(\frac{4\pi}{3}\left(r_o^3 - r_i^3\right)\)
  
  where \(r_i\) is the inner radius and \(r_o\) is the outer radius. Assign a value to a variable for the inner radius, and also assign a value to another variable for the outer radius. Then, using these variables, assign the volume to a third variable. Include comments in the script.

- 2. The atomic weight is the weight of a mole of atoms of a chemical element. For example, the atomic weight of oxygen is 15.9994 and the atomic weight of hydrogen is 1.0079. Write a script that will calculate the molecular weight of hydrogen peroxide, which consists of two atoms of hydrogen and two atoms of oxygen. Include comments in the script. Use `help` to view the comment in your script.

- 3. Write an `input` statement that will prompt the user for the name of a chemical element as a string. Then, find the length of the string.

- 4. The `input` function can be used to enter a vector, such as:
  
  >> vec = input('Enter a vector: ')
  Enter a vector: 4 : 7
  vec =
   4 5 6 7

- 5. Write an `input` statement that will prompt the user for a real number and store it in a variable. Then, use the `fprintf` function to print the value of this variable using two decimal places.

- 6. Experiment in the Command Window, with using the `fprintf` function for real numbers. Make a note of what happens for each. Use `fprintf` to print the real number 12345.6789
  - without specifying any field width
  - in a field width of 10 with 4 decimal places
  - in a field width of 10 with 2 decimal places
  - in a field width of 6 with 4 decimal places
  - in a field width of 2 with 4 decimal places.

- 7. Experiment, in the Command Window, with using the `fprintf` function for integers. Make a note of what happens for each. Use `fprintf` to print the integer 12345
  - without specifying any field width
  - in a field width of 5
  - in a field width of 8
  - in a field width of 3

- 8. In the metric system, fluid flow is measured in cubic meters per second (m^3/s). A cubic foot per second (ft^3/s) is equivalent to 0.028 m^3/s. Write a script titled flowrate that will prompt the user for flow in cubic meters per second and will print the equivalent flow rate in cubic feet per second. Here is an example of running the script. Your script must produce output in exactly the same format as this:

```
>>> flowrate
Enter the flow in m^3/s: 15.2
A flow rate of 15.200 meters per sec
is equivalent to 542.857 feet per sec
```

- 9. Write a script called echostring that will prompt the user for a string and will echo print the string in quotes:

```
>>> echostring
Enter your string: hi there
Your string was: 'hi there'
```

- 10. If the lengths of two sides of a triangle and the angle between them are known, the length of the third side can be calculated. Given the lengths of two sides (b and c) of a triangle, and the angle between them alpha in degrees, the third side a is calculated as follows:

a^2 = b^2 + c^2 - 2 b c cos(alpha)

Write a script thirdside that will prompt the user and read in values for b, c, and alpha (in degrees), and then calculate and print the value of a with three decimal places. The format of the output from the script should look exactly like this:

```
>>> thirdside
Enter the first side: 2.2
Enter the second side: 4.4
Enter the angle between them: 50
The third side is 3.429
```

For more practice, write a function to calculate the third side, so the script will call this function.

- 11. Write a script that will prompt the user for a character, and will print it twice; once left-justified in a field width of 5, and again right-justified in a field width of 3.

- 12. Write a script lumin that will calculate and print the luminosity L of a star in Watts. The luminosity is given by L = 4 pi d^2 b, where d is the distance from the sun in meters and b is the brightness in Watts/meters^2. Here is an example of executing the script:

```
>> lumen
This script will calculate the luminosity of a star.
When prompted, enter the star's distance from the sun
in meters, and its brightness in W/meters squared.
Enter the distance: 1.26e12
Enter the brightness: 2e-17
The luminosity of this star is 399007399.75 watts
```

- 13. In engineering mechanics, a vector is a set of numbers that indicate both magnitude and direction. Units such as velocity and force are vector quantities. An example of a vector could be <234, 4244, 5323> meters/second. This vector describes the velocity of a particle at a certain point in three-dimensional space, <x,y,z>. In solving problems related to vectors, it's handy to know the unit vector of a certain measurement. A unit vector is a vector that has a certain direction, but a magnitude of 1. The equation for a unit vector in three-dimensional space is:
  
  $$ \vec{u} = \frac{(x, y, z)}{\sqrt{x^2 + y^2 + z^2}} $$
  
  Write a script that prompts the user for x, y, and z values, and then calculates the unit vector.

- 14. Write a script that assigns values for the x coordinate and the y coordinate of a point, and then plots this using a green +.

- 15. Plot sin(x) for x values ranging from 0 to pi (in separate Figure Windows):
  - using 10 points in this range
  - using 100 points in this range

- 16. Atmospheric properties, such as temperature, air density, and air pressure, are important in aviation. Create a file that stores temperatures in degrees Kelvin at various altitudes. The altitudes are in the first column and the temperatures in the second. For example, it may look like this:

| Altitude | Temperature |
|---|---|
| 1000 | 288 |
| 2000 | 281 |
| 3000 | 269 |

Write a script that will load this data into a matrix, separate it into vectors, and then plot the data with appropriate axis labels and a title.

- 17. Generate a random integer n. Create a vector of the integers 1 through n in steps of 2, square them, and plot the squares.

- 18. Create a 3 x 6 matrix of random integers, each in the range from 50 to 100. Write this to a file called randfile.dat. Then, create a new matrix of random integers, but this time make it a 2 x 6 matrix of random integers, each in the range from 50 to 100. Append this matrix to the original file. Then, read the file in (which will be to a variable called randfile) just to make sure that worked!

- 19. In hydrology, hyetographs are used to display rainfall intensity during a storm. The intensity could be the amount of rain per hour, recorded every hour for a 24-hour period. Create your own data file to store the intensity in inches per hour every hour for 24 hours. Use a bar chart to display the intensities.
