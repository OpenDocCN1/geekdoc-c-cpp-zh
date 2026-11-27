1) Write a simple script that will calculate the volume of a hollow sphere,

\(\frac{4\pi}{3}(r_o^3 - r_i^3)\)

where \(r_i\) is the inner radius and \(r_o\) is the outer radius. Assign a value to a variable for the inner radius, and also assign a value to another variable for the outer radius. Then, using these variables, assign the volume to a third variable. Include comments in the script.

```
Ch2Ex1.m
% This script calculates the volume of a hollow sphere
% Assign values for the inner and outer radii
ri = 5.1
ro = 6.8
% Calculate the volume
vol = (4*pi)/3*(ro^3-ri^3)
```

2) The atomic weight is the weight of a mole of atoms of a chemical element. For example, the atomic weight of oxygen is 15.9994 and the atomic weight of hydrogen is 1.0079. Write a script that will calculate the molecular weight of hydrogen peroxide, which consists of two atoms of hydrogen and two atoms of oxygen. Include comments in the script. Use **help** to view the comment in your script.

```
Ch2Ex2.m
% Calculates the molecular weight of hydrogen peroxide
% Initialize the atomic weights for oxygen and hydrogen
atWtOxygen = 15.9994;
atWtHydrogen = 1.0079;
% Hydrogen peroxide is 2 atoms of hydrogen and 2 of oxygen
molWtHydrogenPeroxide = 2*atWtHydrogen + 2 * atWtOxygen
```

>> help ch2ex2
Calculates the molecular weight of hydrogen peroxide

3) Write an **input** statement that will prompt the user for the name of a chemical element as a string. Then, find the length of the string.

```
>> elemname = input('Enter a chemical element: ', 's');
Enter a chemical element: hydrogen
>> length(elemname)
ans =
   8
```