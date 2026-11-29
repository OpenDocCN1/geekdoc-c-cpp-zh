```
cout << "ndist3 = "; dist3.showdist();
cout << endl;
return 0;
}
```

This program starts with a distance dist2 set to an initial value and adds to it a distance dist1, whose value is supplied by the user, to obtain the sum of the distances. It then displays all three distances:

Enter feet: 17
Enter inches: 5.75
dist1 = 17'-5.75""
dist2 = 11'-6.25""
dist3 = 29'-0"

Let's see how the new features in this program are implemented.

# **_Overloaded Constructors_**

It is convenient to be able to give variables of type Distance a value when they are first created. That is, we would like to use definitions like

```
Distance width(5, 6.25);
```

which defines an object, width, and simultaneously initializes it to a value of 5 for feet and 6.25 for inches.

```
Distance(int ft, float in) : feet(ft), inches(in)
{ }
```

This sets the member data feet and inches to whatever values are passed as arguments to the constructor.

we also want to define variables of type Distance without initializing them, as we did in ENGLOBJ.

```
Distance dist1, dist2;
```

In that program there was no constructor, but our definitions worked just fine. How could they work without a constructor? Because an implicit no-argument constructor is built into the program automatically by the compiler, and it is