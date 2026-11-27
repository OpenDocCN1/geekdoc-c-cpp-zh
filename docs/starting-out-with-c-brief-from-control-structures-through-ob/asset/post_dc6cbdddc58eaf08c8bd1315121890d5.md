
### B) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : protected Checkpoint
Indicate whether each member of the CheckPoint class is private,
protected, public, or inaccessible:
- a
- b
- c
- setA
- setB
- setC

### C) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : public Checkpoint
Indicate whether each member of the CheckPoint class is private,
protected, public, or inaccessible:
- a
- b
- c
- setA
- setB
- setC

### D) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : Checkpoint
Is the CheckPoint class a private, public, or protected base class?

## 15.3 Constructors and Destructors in Base and Derived Classes

**CONCEPT:** The base class's constructor is called before the derived class's constructor. The destructors are called in reverse order, with the derived class's destructor being called first.

In inheritance, the base class constructor is called before the derived class constructor. Destructors are called in reverse order. Program 15-4 shows a simple set of demonstration classes, each with a default constructor and a destructor. The DerivedClass class is derived from the BaseClass class. Messages are displayed by the constructors and destructors to demonstrate when each is called.

### Program 15-4

```cpp
1 // This program demonstrates the order in which base and
2 // derived class constructors and destructors are called.
3 #include <iostream>
4 using namespace std;
5
6 //***************************************************************
7 // BaseClass declaration *
8 //***************************************************************
class BaseClass
{
public:
    BaseClass() // Constructor
    {
        cout << "This is the BaseClass constructor.\n";
    }

    ~BaseClass() // Destructor
    {
        cout << "This is the BaseClass destructor.\n";
    }
};
//****************************************************
// DerivedClass declaration *
//****************************************************

class DerivedClass : public BaseClass
{
public:
    DerivedClass() // Constructor
    {
        cout << "This is the DerivedClass constructor.\n";
    }

    ~DerivedClass() // Destructor
    {
        cout << "This is the DerivedClass destructor.\n";
    }
};
//****************************************************
// main function *
//****************************************************

int main()
{
    cout << "We will now define a DerivedClass object.\n";

    DerivedClass object;

    cout << "The program is now going to end.\n";
    return 0;
}
```

**Program Output**
We will now define a DerivedClass object.
This is the BaseClass constructor.
This is the DerivedClass constructor.
The program is now going to end.
This is the DerivedClass destructor.
This is the BaseClass destructor.

### Passing Arguments to Base Class Constructors

In Program 15-4, both the base class and derived class have default constructors, that are called automatically. But what if the base class's constructor takes arguments? What if there is more than one constructor in the base class? The answer to these questions is to let the derived class constructor pass arguments to the base class constructor. For example, consider the following class:

### Contents of Rectangle.h

```cpp
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
   private:
      double width;
      double length;

   public:
      // Default constructor
      Rectangle()
      {
         width = 0.0;
         length = 0.0;
      }

      // Constructor #2
      Rectangle(double w, double len)
      {
         width = w;
         length = len;
      }

      double getWidth() const
      {
         return width;
      }

      double getLength() const
      {
         return length;
      }

      double getArea() const
      {
         return width * length;
   }
};
#endif
```

This class is designed to hold data about a rectangle. It specifies two constructors. The default constructor, in lines 11 through 13, simply initializes the width and length member variables to 0.0. The second constructor, in lines 16 through 18, takes two arguments, which are assigned to the width and length member variables. Now let's look at a class that is derived from the Rectangle class:

### Contents of Cube.h

```cpp
#ifndef CUBE_H
#define CUBE_H

#include "Rectangle.h"

class Cube : public Rectangle
{
   protected:
      double height;
      double volume;

   public:
      // Default constructor
      Cube() : Rectangle()
      {
         height = 0.0; volume = 0.0;
      }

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

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_914_0.png)

The general format of this type of constructor declaration is

```
ClassName::ClassName(ParameterList) : BaseClassName(ArgumentList)
```

You can also pass arguments to the base class constructor, as shown in the Cube class's second constructor. Look at line 16:

```
Cube(double w, double len, double h) : Rectangle(w, len)
```

This Cube class constructor has three parameters: w, len, and h. Notice that the Rectangle class's constructor is called, and the w and len parameters are passed as arguments. This causes the Rectangle class's second constructor to be called.

You only write this notation in the definition of a constructor, not in a prototype. In this example, the derived class constructor is written inline (inside the class declaration), so the notation that contains the call to the base class constructor appears here. If the constructor were defined outside the class, the notation would appear in the function header. For example, the cube class could appear as follows.

```cpp
class Cube : public Rectangle
{
protected:
    double height;
    double volume;
public:
    // Default constructor
    Cube() : Rectangle()
    { height = 0.0; volume = 0.0; }

    // Constructor #2
    Cube(double, double, double);

    double getHeight() const
    { return height; }

    double getVolume() const
    { return volume; }
};

// Cube class constructor #2
Cube::Cube(double w, double len, double h) : Rectangle(w, len)
{
    height = h;
    volume = getArea() * h;
}
```

The base class constructor is always executed before the derived class constructor. When the Rectangle constructor finishes, the cube constructor is then executed.

Any literal value or variable that is in scope may be used as an argument to the derived class constructor. Usually, one or more of the arguments passed to the derived class constructor are, in turn, passed to the base class constructor. The values that may be used as base class constructor arguments are

- Derived class constructor parameters
- Literal values
- Global variables that are accessible to the file containing the derived class constructor definition
- Expressions involving any of these items

### Program 15-5

```cpp
1 // This program demonstrates passing arguments to a base
2 // class constructor.
3 #include <iostream>
4 #include "Cube.h"
5 using namespace std;
6

int main()
{
    double cubeWidth; // To hold the cube's width
    double cubeLength; // To hold the cube's length
    double cubeHeight; // To hold the cube's height
    // Get the width, length, and height of
    // the cube from the user.
    cout << "Enter the dimensions of a cube:\n";
    cout << "Width: ";
    cin >> cubeWidth;
    cout << "Length: ";
    cin >> cubeLength;
    cout << "Height: ";
    cin >> cubeHeight;
    // Define a Cube object and use the dimensions
    // entered by the user.
    Cube myCube(cubeWidth, cubeLength, cubeHeight);
    // Display the Cube object's properties.
    cout << "Here are the cube's properties:\n";
    cout << "Width: " << myCube.getWidth() << endl;
    cout << "Length: " << myCube.getLength() << endl;
    cout << "Height: " << myCube.getHeight() << endl;
    cout << "Base area: " << myCube.getArea() << endl;
    cout << "Volume: " << myCube.getVolume() << endl;
    return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter the dimensions of a cube:
Width: **10 [Enter]**
Length: **15 [Enter]**
Height: **12 [Enter]**
Here are the cube's properties:
Width: 10
Length: 15
Height: 12
Base area: 150
Volume: 1800

> **NOTE:** If the base class has no default constructor, then the derived class must have a constructor that calls one of the base class constructors.
