# Exercises

1. Add a new class called ClassC, which is a subclass of ClassB, to Program 8.1. Make an initVar method that sets the value of its instance variable x to 300. Write a test routine that declares ClassA, ClassB, and ClassC objects and invokes their corresponding initVar methods.

2. When dealing with higher-resolution devices, you might need to use a coordinate system that enables you to specify points as floating-point values instead of as simple integers. (iOS uses a structure called CGRect for working with rectangles. All coordinates and sizes are expressed as floating point numbers when working with such rectangles.) Modify the XYPoint and Rectangle classes from this chapter to deal with floating-point numbers. The rectangle's width, height, area, and perimeter should all work with floating-point numbers as well.

3. Modify Program 8.1 to add a new class called ClassB2 that, like ClassB, is a subclass of ClassA.
What can you say about the relationship between ClassB and ClassB2?
Identify the hierarchical relationship between the NSObject class, ClassA, ClassB, and ClassB2.
What is the superclass of ClassB?
What is the superclass of ClassB2?
How many subclasses can a class have, and how many superclasses can it have?

4. Write a Rectangle method called translate: that takes an XYPoint object as its argument. Have it translate the rectangle's origin by the specified vector. Note: Translation simply means moving the point from one place to another.

5. Define a new class called GraphicObject, and make it a subclass of NSObject. Define instance variables in your new class as follows:

Click here to view code image

```
int    fillColor;    // 32-bit color
BOOL   filled;       // Is the object filled?
int    lineColor;    // 32-bit line color
```

Write methods to set and retrieve the variables defined previously.
Make the Rectangle class a subclass of GraphicObject.
Define new classes, Circle and Triangle, which are also subclasses of GraphicObject. Write methods to set and retrieve the various parameters for these objects and also to calculate the circle's circumference and area, and the triangle's perimeter and area.

6. Write a Rectangle method called containsPoint: that takes an XYPoint object as its argument:

Click here to view code image

```
- (BOOL) containsPoint: (XYPoint *) aPoint;
```

Have the method return the BOOL value YES if the rectangle encloses the specified point and NO if it does not.