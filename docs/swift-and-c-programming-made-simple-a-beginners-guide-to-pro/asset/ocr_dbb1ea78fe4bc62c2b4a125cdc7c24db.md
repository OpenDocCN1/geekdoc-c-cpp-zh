```
rect1.length = 5.0; // Accessing and assigning a value to
the 'length' attribute
rect1.width = 3.0; // Accessing and assigning a value to
the 'width' attribute
```

```
double area = rect1.calculateArea(); // Accessing and
calling the 'calculateArea' method
```

```
std::cout << "Area: " << area << std::endl;
...
```

In this example, we access the attributes of the `rect1` object using the dot operator and assign values to them. We also call the `calculateArea()` method to calculate the area of the rectangle.

# ## Constructors and Destructors

Constructors and destructors are special member functions of a class that are automatically called when objects are created and destroyed, respectively.

A constructor is used to initialize the object's attributes and perform any necessary setup. It has the same name as the class and is declared without a return type. Here's an example:

```
...cpp
```