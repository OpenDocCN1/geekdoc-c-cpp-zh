```
double Area ()
{ return side_a * side_b; }

private:
double side_a;
double side_b;
};
```

A similar definition can be constructed for a class for a circle, as shown below. This class contains one private data member for the radius and a public overload constructor and a method to calculate the area.

```
class Circle {
public:
Circle ( double x )
{ radius = x; }
double Area ()
{ return radius * radius * 3.14; }

private:
double radius;
};
```

The definitions of the classes for the other three figures will be left as an exercise at the end of the chapter. In the two classes just defined, we see that the method headers for the two Area methods are identical. The contents of the formulas for the areas is what differs from one method definition to the next.

# 18.2.1 The Abstract Data Type (ADT)

In order to guarantee that these definitions of the methods for Area will have identical headers, we need to introduce the formality of the ADT. This formality will provide a formal definition of the Area method, which must be adhered to by each of the classes of figures that are named above. To set up this formality, we establish a Figure class, which