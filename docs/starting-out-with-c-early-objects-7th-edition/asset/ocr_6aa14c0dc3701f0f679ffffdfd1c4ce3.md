memory assigned to hold the values stored in
its member variables.

# Accessing an Object's Members

Public members of a class object are accessed
with the dot operator. For example, the following
statements call the setRadius function of circle
and circle2.

```
circle.setRadius(1);    // This sets circle's radius to 1.
circle2.setRadius(2.5); // This sets circle2's radius to 2.5.
```

Now that the radii have been set, we can call the
getArea member function to return the area of the
Circle objects:

```
cout << "The area of circle is " << circle.getArea() << endl;
cout << "The area of circle2 is " << circle2.getArea() << endl;
```

Program 7-1 is a complete program that
demonstrates the Circle class. Notice that the
statements to create and use Circle objects are in
main, not in the Circle class declaration.

# Program 7-1