# # Uniform Initialization

Before C++11, initialization of types was not always uniform. For example, take the following definition of a circle, once as a structure, once as a class:

```
struct CircleStruct
{
    int x, y;
    double radius;
};

class CircleClass
{
public:
    CircleClass(int x, int y, double radius)
    : mX(x), mY(y), mRadius(radius) {}

private:
    int mX, mY;
    double mRadius;
};
```

Code snippet from UniformInitialization/UniformInitialization.cpp

In pre-C++11, initialization of a variable of type CircleStruct and a variable of type CircleClass looks different:

```
CircleStruct myCircle1 = {10, 10, 2.5};
CircleClass myCircle2(10, 10, 2.5);
```

Code snippet from UniformInitialization/UniformInitialization.cpp

For the structure version you can use the (...) syntax. However, for the class version you need to call the constructor using function notation (...).

C++11 allows you to more uniformly use the { ... } syntax to initialize types. Using that, you can rewrite the above as follows:

```
CircleStruct myCircle3 = {10, 10, 2.5};
CircleClass myCircle4 = {10, 10, 2.5};
```

Code snippet from UniformInitialization/UniformInitialization.cpp

The definition of myCircle4 will automatically call the constructor of CircleClass. The use of the equal sign is even optional, so the following is identical.

```
CircleStruct myCircle5{10, 10, 2.5};
CircleClass myCircle6{10, 10, 2.5};
```

Code snippet from UniformInitialization/UniformInitialization.cpp