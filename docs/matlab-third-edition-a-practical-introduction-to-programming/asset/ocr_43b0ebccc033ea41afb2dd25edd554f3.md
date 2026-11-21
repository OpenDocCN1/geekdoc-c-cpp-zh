formulas are c = c/(2πr) and a = πr² where r is the radius, c is the circumference, and a is the area. Write the two functions.

```
cirscript.m
n = randi(4);
for i = 1:n
    circ = input('Enter the circumference of the circle:');
    [rad, area] = radarea(circ);
    dispra(rad,area)
end
```

22. The resistance R in ohms of a conductor is given by R = E/I where E is the potential in volts and I is the current in amperes. Write a script that will: call a function to prompt the user for the potential and the current call a function that will print the resistance; this will call a subfunction to calculate and return the resistance. Write the functions as well.

23. The power in watts is given by P = EI. Modify the program in Exercise 22 to calculate and print both the resistance and the power. Modify the subfunction so that it calculates and returns both values.

24. The distance between any two points (x1,y1) and (x2,y2) is given by: distance = √((x1 - x2)² + (y1 - y2)²)

The area of a triangle is:

area = √(s * (s - a) * (s - b) * (s - c))

where a, b, and c are the lengths of the sides of the triangle. Write a script that will prompt the user to enter the coordinates of three points that determine a triangle (e.g. the x and y coordinates of each point). The script will then calculate and print the area of the triangle. It will call one function to calculate the area of the triangle. This function will call a subfunction that calculates the length of the side formed by any two points (the distance between them).

25. Write a program to write a temperature conversion chart to a file. The main script will: call a function that explains what the program will do call a function to prompt the user for the minimum and maximum temperatures in degrees Fahrenheit, and return both values; this function checks to make sure that the minimum is less than the maximum, and calls a subfunction to swap the values if not call a function to write temperatures to a file — the temperature in degrees F from the minimum to the maximum in one column and the corresponding