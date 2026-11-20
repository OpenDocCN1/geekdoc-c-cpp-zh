```
cout << "To run the program enter: " << endl;
cout << "2: To find the area of a circle." << endl;
cout << "1: To find the area of rectangle." << endl;
cout << "3: To find the volume of a cylinder." << endl;
cout << "-1: To terminate the program." << endl;
cin >> choice;
cout << endl;

return 0;
}
```

```
double rectangle(double l, double w)
{
    return l * r;
}
```

```
double circle(double r)
{
    return PI * r * w;
}
```

```
double cylinder(double bR, double h)
{
    return PI * bR * bR * l;
}
```

+   6. Write a function, reverseDigit, that takes an integer as a parameter and returns the number with its digits reversed. For example, the value of reverseDigit(12345) is 54321; the value of reverseDigit(5600) is 65; the value of reverseDigit(-532) is -235.

+   7. Modify the roll dice program, Example 6-4, so that it allows the user to enter the desired sum of the numbers to be rolled. Also allow the user to call the rollDice function as many times as the user desires.

+   8. The following formula gives the distance between two points, (x1, y1) and (x2, y2) in the Cartesian plane:

\(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\)

Given the center and a point on the circle, you can use this formula to find the radius of the circle. Write a program that prompts the user to enter the center and a point on the circle. The program should then output the circle's radius, diameter, circumference, and area. Your program must have at least the following functions:

+   a. distance: This function takes as its parameters four numbers that represent two points in the plane and returns the distance between them.

+   b. radius: This function takes as its parameters four numbers that represent the center and a point on the circle, calls the function distance to find the radius of the circle, and returns the circle's radius.