# Figure 13-4

The Insect class describes the attributes and functions that a particular type of object may have.

![](bbox=[0.4, 0.153, 0.625, 0.283])

The housefly object is an instance of the Insect class. It has the attributes and functions described by the Insect class.

The mosquito object is an instance of the Insect class. It has the attributes and functions described by the Insect class.

At the beginning of this section we discussed how a procedural program that works with rectangles might have variables to hold the rectangle's width and length, and separate functions to do things like store values in the variables and make calculations. The program would pass the variables to the functions as needed. In an object-oriented program, we would create a Rectangle class which would encapsulate the data (width and length) and the functions that work with the data. Figure 13-5 shows a representation of such a class.

# Figure 13-5

```
Member Variables
double width;
double length;
Member Functions
void setWidth(double w)
{ ... function code ... }
void setLength(double len)
{ ... function code ... }
double getWidth()
{ ... function code ... }
double getLength()
{ ... function code ... }
double getArea()
{ ... function code ... }
```

In the object-oriented approach, the variables and functions are all members of the Rectangle class. When we need to work with a rectangle in our program, we create a Rectangle object, which is an instance of the Rectangle class. When we need to perform an operation on the Rectangle object's data, we use that object to call the appropriate member function. For example, if we need to get the area of the rectangle, we use the object to call the getArea member function. The getArea member function would be designed to calculate the area of that object's rectangle, and return the value.