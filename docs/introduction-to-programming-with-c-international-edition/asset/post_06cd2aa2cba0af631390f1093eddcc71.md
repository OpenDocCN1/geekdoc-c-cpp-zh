
15.4 True or false? When invoking a constructor from a derived class, its base class's no-arg constructor is always invoked.

15.5 What is the printout of running the program in (a)? What problem arises in compiling the program in (b)?

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked";
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent(int x)
    {
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

15.6 Show the output of the following code:

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked" << endl;
    }
    ~Parent()
    {
        cout << "Parent's destructor is invoked" << endl;
    }
};
class Child: public Parent
{
public:
    Child()
    {
        cout << "Child's no-arg constructor is invoked" << endl;
    }
    ~Child()
    {
        cout << "Child's destructor is invoked" << endl;
    }
};
int main()
{
    Child c1;
    Child c2;
    return 0;
}
```

- 15.7 If a base class has a customized copy constructor and assignment operator, how should you define the copy constructor and the assignment operator in the derived class?
- 15.8 If a base class has a customized destructor, are you required to implement the destructor in the derived class?

## 15.5 Redefining Functions

A function defined in the base class can be redefined in the derived classes.

The toString() function is defined in the GeometricObject class to return a string “Geometric object” (lines 35–38 in Listing 15.2) as follows:

```cpp
string GeometricObject::toString() const
{
    return "Geometric object";
}
```

To redefine a base class’s function in the derived class, you need to add the function’s prototype in the derived class’s header file, and provide a new implementation for the function in the derived class’s implementation file.

The toString() function is redefined in the Circle class (lines 55–58 in Listing 15.4) as follows:

```cpp
string Circle::toString() const
{
    return "Circle object";
}
```

The toString() function is redefined in the Rectangle class (lines 63–66 in Listing 15.6) as follows:

```cpp
string Rectangle::toString() const
{
    return "Rectangle object";
}
```

So, the following code

```cpp
create GeometricObject invoke toString
1 GeometricObject shape;
2 cout << "shape.toString() returns " << shape.toString() << endl;
3
4 Circle circle(5);
5 cout << "circle.toString() returns " << circle.toString() << endl;
6
7 Rectangle rectangle(4, 6);
8 cout << "rectangle.toString() returns "
9 << rectangle.toString() << endl;
```

displays:

```
shape.toString() returns Geometric object
circle.toString() returns Circle object
rectangle.toString() returns Rectangle object
```

The code creates a GeometricObject in line 1. The toString function defined in GeometricObject is invoked in line 2, since shape's type is GeometricObject.

The code creates a Circle object in line 4. The toString function defined in Circle is invoked in line 5, since circle's type is Circle.

The code creates a Rectangle object in line 7. The toString function is invoked in line 9, since rectangle's type is Rectangle.

If you wish to invoke the toString function defined in the GeometricObject class on the calling object circle, use the scope resolution operator (::) with the base class name. For example, the following code

```cpp
Circle circle(5);
cout << "circle.toString() returns " << circle.toString() << endl;
cout << "Invoke the base class's toString() to return "
<< circle.GeometricObject::toString();
```

displays:

```
circle.toString() returns Circle object
Invoke the base class's toString() to return Geometric object
```

> **Note**
> In Section 6.7, "Overloading Functions," you learned about overloading functions. Overloading a function is a way to provide more than one function with the same name but with different signatures to distinguish them. To redefine a function, the function must be defined in the derived class using the same signature and same return type as in its base class.

- 15.9 What is the difference between overloading a function and redefining a function?
- 15.10 True or false? (1) You can redefine a private function defined in a base class. (2) You can redefine a static function defined in a base class. (3) You can redefine a constructor.

## 15.6 Polymorphism

Polymorphism means that a variable of a supertype can refer to a subtype object.

The three pillars of object-oriented programming are encapsulation, inheritance, and polymorphism. You have already learned the first two. This section introduces polymorphism.

First, let us define two useful terms: subtype and supertype. A class defines a type. A type defined by a derived class is called a subtype, and a type defined by its base class is called a supertype. Therefore, you can say that Circle is a subtype of GeometricObject and GeometricObject is a supertype for Circle.

The inheritance relationship enables a derived class to inherit features from its base class with additional new features. A derived class is a specialization of its base class; every instance of a derived class is also an instance of its base class, but not vice versa. For example, every circle is a geometric object, but not every geometric object is a circle. Therefore, you can always pass an instance of a derived class to a parameter of its base class type. Consider the code in Listing 15.9.

### LISTING 15.9 PolymorphismDemo.cpp

```cpp
#include <iostream>
#include "GeometricObject.h"
#include "DerivedCircle.h"
#include "DerivedRectangle.h"

using namespace std;

void displayGeometricObject(const GeometricObject& g)
{
    cout << g.toString() << endl;
}

int main()
{
    GeometricObject geometricObject;
    displayGeometricObject(geometricObject);

    Circle circle(5);
    displayGeometricObject(circle);

    Rectangle rectangle(4, 6);
    displayGeometricObject(rectangle);

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_600_0.png)

The function displayGeometricObject (line 8) takes a parameter of the GeometricObject type. You can invoke displayGeometricObject by passing any instance of GeometricObject, Circle, and Rectangle (lines 16, 19, 22). An object of a derived class can be used wherever its base class object is used. This is commonly known as polymorphism (from a Greek word meaning “many forms”). In simple terms, polymorphism means that a variable of a supertype can refer to a subtype object.

## 15.11 What is a subtype and a supertype? What is polymorphism?

## 15.7 Virtual Functions and Dynamic Binding

A function can be implemented in several classes along the inheritance chain. Virtual functions enable the system to decide which function is invoked at runtime based on the actual type of the object.

The program in Listing 15.9 defines the displayGeometricObject function that invokes the toString function on a GeometricObject (line 10).

The displayGeometricObject function is invoked in lines 16, 19, 22 by passing an object of GeometricObject, Circle, and Rectangle, respectively. As shown in the output, the toString() function defined in class GeometricObject is invoked. Can you invoke the toString() function defined in class Circle when executing displayGeometricObject(circle), the toString() function defined in Rectangle when executing displayGeometricObject(rectangle), and the toString() function defined in GeometricObject when executing displayGeometricObject(geometricObject)? You can do so simply by declaring toString as a virtual function in the base class GeometricObject.

Suppose you replace line 15 in Listing 15.1 with the following function declaration:

```cpp
virtual string toString() const;
```

Now if you rerun Listing 15.9, you will see the following output:

![](img/a3e51f581794c1a71fc8822a36605679_601_0.png)

With the toString() function defined as virtual in the base class, C++ dynamically determines which toString() function to invoke at runtime. When invoking displayGeometricObject(circle), a Circle object is passed to g by reference. Since g refers to an object of the Circle type, the toString function defined in class Circle is invoked. The capability of determining which function to invoke at runtime is known as dynamic binding.

> **Note** In C++, redefining a virtual function in a derived class is called overriding a function.

To enable dynamic binding for a function, you need to do two things:

- The function must be defined virtual in the base class.
- The variable that references the object must be passed by reference or passed as a pointer in the virtual function.

Listing 15.9 passes the object to a parameter by reference (line 8); alternatively, you can rewrite lines 8–11 by passing a pointer, as in Listing 15.10:

### LISTING 15.10 VirtualFunctionDemoUsingPointer.cpp

```cpp
#include <iostream>
#include "GeometricObject.h" // toString() is defined virtual now
#include "DerivedCircle.h"
#include "DerivedRectangle.h"

using namespace std;

void displayGeometricObject(const GeometricObject* g)
{
   cout << (*g).toString() << endl;
}

int main()
```
