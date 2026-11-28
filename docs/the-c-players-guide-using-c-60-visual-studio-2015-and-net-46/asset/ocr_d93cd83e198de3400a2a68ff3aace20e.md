right type of data before we can do anything with it. So to convert to the right data type, we're going to use another method that converts any of the built-in data types to another. For example, to convert this to an integer, we do this:

```
int aNumber = Convert.ToInt32(whatTheUserTyped);
```

There are similar methods for each of the other data types. For instance, ToInt16 is for the type short, ToBoolean is for the type bool, ToDouble is for double, and so on. The one for the float type is tricky: ToSingle. Contrasted with the double type, the float type is said to have “single” precision.

These Convert.ToWhatever methods to convert things besides just strings. Any of the built-in types can be converted to any of the other built-in types. For instance, you could do the following to change a double to a float, or a bool to an int using the code below:

```
bool b = false;
int l = Convert.ToInt32(b);

double d = 3.4;
float f = Convert.ToSingle(d);
```

# A Complete Sample Program

We now know enough to make a program that does something real: getting information from the user, doing basic stuff with it, and printing the results. Our next step is to actually make a real program. Even if you’ve been skipping the Try It Out! sections, take a few minutes and do the one below. While most of these Try It Out! sections have example code online, as I described in the Introduction, I’ve actually put my sample code for this particular problem here in the book as well.

Spend some time and actually write the program below. When you’ve got it complete, or if you get hung up on it, go down and compare what you’ve got with my code below. (It’s worth mentioning that just because yours is different from the code below, doesn’t mean it is wrong. There are always more than one way to get things done.)

# Try It Out!

Cylinders: A Complete Program. We’re going to create a simple program that will tell the user interesting information about a cylinder. A cylinder is usually defined by a height (h) and radius of the base (r). Create a program that allows the user to type in these two values. We’ll do some math with those values to figure out the volume of that cylinder, as well as the surface area. (Don’t worry about the formulas; I’ll provide them to you.) The program will then output the results to the user.

The formula for the volume of a cylinder is this:

![](bbox=[0.4, 0.79, 0.55, 0.82])

The formula for the surface area of a cylinder is this:

![](bbox=[0.4, 0.86, 0.58, 0.89])

In both of these equations, r is the radius of the cylinder, h is the height of the cylinder, and of course, π = 3.1415926.