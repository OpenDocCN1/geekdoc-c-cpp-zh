```
10 Console.Write("Enter radius of sphere: ");
11 double radius = double.Parse(Console.ReadLine());
12 Console.WriteLine("Volume is {0:F3};\n", SphereVolume(radius));
13 }
14
15 // calculate and return sphere volume
16 static double SphereVolume(double radius) =>
17 (4.0 / 3.0) * Math.PI * Math.Pow(radius, 3);
18 }
```

Enter radius of sphere: 4
Volume is 268.083

# Fig. 7.22 | Solution to Exercise 7.6. (Part 2 of 2).

# # Exercises

# ## 7.7

What is the value of the double variable x after each of the following statements is executed?

+   a) x = Math.Abs(7.5);
+   b) x = Math.Floor(7.5);
+   c) x = Math.Abs(0.0);
+   d) x = Math.Ceiling(0.0);
+   e) x = Math.Abs(-6.4);
+   f) x = Math.Ceiling(-6.4);
+   g) x = Math.Ceiling(-Math.Abs(-8 + Math.Floor(-5.5)));

# ## 7.8

(Hire Charges) A cab charges a minimum fare of $13.00 for the first five kilometers of a ride and an additional $1.68 per kilometer for each kilometer or part thereof after that. With further charges a $30 per hour for waiting. Write an app that calculates and displays the fare along with the waiting charges, if any, for each customer who hired the cab yesterday. You should enter the kilometers traveled for each customer and waiting charges, if any. The app should display the fare for the current customer and should calculate and display the running total of yesterday’s earnings. The app should use method FindCabFare to determine the charge for each customer.

# ## 7.9

(Calculating sin(x)) An app of method Math.Sin is finding the sine of an angle in radians. The statement

```
y = Math.Sin(x);
```

will find the sine of the angle x. Write an app that reads the value of an angle in degrees, converts it into radians (angle in radians = angle in degrees x π / 180) and uses the preceding statement along with the round function to find the sine value to one decimal place. For each angle read, display both the sine as well as the cosecant value for the angle. The cosecant of an angle is the reciprocal of the sine.

# ## 7.10

(Rounding to a Specific Decimal Place) Math.Floor may be used to round a number to a specific decimal place. The statement

```
y = Math.Floor(x * 10 + 0.5) / 10;
```

rounds x to the tenths position (i.e., the first position to the right of the decimal point). The statement

```
y = Math.Floor(x * 100 + 0.5) / 100;
```

rounds x to the hundredths position (i.e., the second position to the right of the decimal point). Write an app that defines four expression-bodied methods for rounding a number x in various ways:

+   a) RoundToInteger(number)
+   b) RoundToTenths(number)