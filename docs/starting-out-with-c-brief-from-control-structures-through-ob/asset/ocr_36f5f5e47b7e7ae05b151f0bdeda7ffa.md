```
// Constructor #2
Cube(double w, double len, double h) : Rectangle(w, len)
{
    height = h;
    volume = getArea() * h;
}
double getHeight() const
{
    return height;
}
double getVolume() const
{
    return volume;
}
#endif
```

The cube class is designed to hold data about cubes, which not only have a length and width, but a height and volume as well. Look at line 12, which is the first line of the Cube class's default constructor:

```
Cube() : Rectangle()
```

Notice the added notation in the header of the constructor. A colon is placed after the derived class constructor's parentheses, followed by a function call to a base class constructor. In this case, the base class's default constructor is being called. When this cube class constructor executes, it will first call the Rectangle class's default constructor. This is illustrated here:

![](bbox=[0.25, 0.48, 0.55, 0.56])

The general format of this type of constructor declaration is

ClassName::ClassName(ParameterList) : BaseClassName(ArgumentList)

You can also pass arguments to the base class constructor, as shown in the Cube class's second constructor. Look at line 16:

```
Cube(double w, double len, double h) : Rectangle(w, len)
```

This Cube class constructor has three parameters: w, len, and h. Notice that the Rectangle class's constructor is called, and the w and len parameters are passed as arguments. This causes the Rectangle class's second constructor to be called.

You only write this notation in the definition of a constructor, not in a prototype. In this example, the derived class constructor is written inline (inside the class declaration), so the notation that contains the call to the base class constructor appears here. If the constructor were defined outside the class, the notation would appear in the function header. For example, the cube class could appear as follows.