created with no constructor arguments, the default constructor is used. This executes for every object in the array. This occurs in Program 8-26.

When the array of Circle objects was first created, the default constructor executed for each object in the array and assigned its radius the value 1.0. We never saw this because the call made to the setRadius member function of each object replaced its new value passed to setRadius. If we commented out lines 15 through 20 of Program 8-30, no calls would be made to setRadius and each object in the array would still have a radius of 1.0. This is shown in lines 26 through 29 gets and prints the area. The output would look like this:

+   Here are the areas of the 4 circles.
+   circle 1 3.14
+   circle 2 12.56
+   circle 3 31.4
+   circle 4 3.14

This version of Program 8-26 can be found on the student CD with the name pr8-26b.cpp.

It is also possible to create an array of objects and have another constructor called for each object. To do this you must use an initialization list. The following array definition and initialization list creates four Circle objects and initializes them to the same four values that were input in the original Program 8-26 sample run.

```
Circle circles[NUM_CIRCLES] = { 0.5, 2.0, 2.5, 10.0 };
```

This invokes the constructor that accepts one double argument and sets the radius shown here.