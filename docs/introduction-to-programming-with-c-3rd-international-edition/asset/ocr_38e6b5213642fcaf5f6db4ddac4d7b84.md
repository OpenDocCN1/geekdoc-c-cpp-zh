```
<< " filled: " << circle.isFilled() ? "true" : "false")
<< " radius: " << circle.getRadius()
<< " area: " << circle.getArea()
<< " perimeter: " << circle.getPerimeter() << endl;
}
Rectangle rectangle(2, 3);
rectangle.setColor("orange");
rectangle.setFilled(true);
cout << rectangle.toString() << endl
<< " filled: " << rectangle.isFilled() ? "true" : "false")
<< " width: " << rectangle.getWidth()
<< " height: " << rectangle.getHeight()
<< " area: " << rectangle.getArea()
<< " perimeter: " << rectangle.getPerimeter() << endl;
return 0;
}
```

| Object | Details |
| :--- | :--- |
| Geometric Object | color: red filled: true |
| Circle object | color: black filled: false radius: 5 area: 78.5397 perimeter: 31.4159 |
| Rectangle object | color: black filled: false width: 2 height: 3 area: 6 perimeter: 10 |

![](bbox=[0.745, 0.365, 0.795, 0.405])

The program creates a GeometricObject and invokes its functions setColor, setFilled, toString, getColor, and isFilled in lines 9–14.

The program creates a Circle object and invokes its functions setColor, setFilled, toString, getColor, isFilled, getRadius, getArea, and getPerimeter in lines 16–24. Note that the setColor and setFilled functions are defined in the GeometricObject class and inherited in the Circle class.

The program creates a Rectangle object and invokes its functions setColor, setFilled, toString, getColor, isFilled, getWidth, getHeight, getArea, and getPerimeter in lines 26–35. Note that the setColor and setFilled functions are defined in the GeometricObject class and inherited in the Rectangle class.

Note the following points about inheritance:

+   Private data fields in a base class are not accessible outside the class. Therefore, they cannot be used directly in a derived class. They can, however, be accessed/mutated through public accessor/mutator if defined in the base class.

+   Not all is-a relationships should be modeled using inheritance. For example, a square is a rectangle, but you should not define a Square class to extend a Rectangle class, because there is nothing to extend (or supplement) from a rectangle to a square. Rather, you should define a Square class to extend the GeometricObject class. For class A to extend class B, A should contain more detailed information than B.

+   Inheritance is used to model the is-a relationship. Do not blindly extend a class just for the sake of reusing functions. For example, it makes no sense for a Tree class to extend a Person class, even though they share common properties such as height and weight. A derived class and its base class must have the is-a relationship.

+   C++ allows you to derive a derived class from several classes. This capability is known as multiple inheritance, which is discussed in Supplement IV.A.