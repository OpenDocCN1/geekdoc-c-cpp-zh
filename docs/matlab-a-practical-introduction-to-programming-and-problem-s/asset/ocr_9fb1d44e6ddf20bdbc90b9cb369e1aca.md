For example, to determine and print whether or not a random number in the range from 0 to 1 is less than 0.5, an if-else statement could be used:

```
if rand < 0.5
    disp('It was less than .5')
else
    disp('It was not less than .5')
end
```

# PRACTICE 3.3

Write a script printsindegrad that will:

+   1. Prompt the user for an angle
+   2. Prompt the user for (b)adians or (d)egrees, with radians as the default.
+   3. If the user enters 'd', the sin function will be used to get the sine of the angle in degrees; otherwise, the sin function will be used. Which sine function to use will be based solely on whether the user enters a 'd' or not. A 'd' means degrees, so sind is used; otherwise, for any other character the default of radians is assumed so sin is used.
+   4. Print the result.

Here are examples of running the script:

```
>> printsindegrad
Enter the angle: 45
Enter the angle: 45
(r)adians (the default) or (d)egrees: d
The sin is 0.71

>> printsindegrad
Enter the angle: pi
(r)adians (the default) or (d)egrees: r
The sin is 0.00
```

One application of an if-else statement is to check for errors in the inputs to a script (this is called error-checking). For example, an earlier script prompted the user for a radius, and then used that to calculate the area of a circle. However, it did not check to make sure that the radius was valid (e.g., a positive number). Here is a modified script that checks the radius:

```
checkradius.m
% This script calculates the area of a circle
% It error-checks the user's radius
radius = input('Please enter the radius: ');
if radius < 0
    fprintf('Sorry: %.2f is not a valid radius\n', radius)
else
    area = calcarea(radius);
    fprintf('For a circle with a radius of %.2f', radius)
    fprintf(' the area is %.2f\n',area)
end
```