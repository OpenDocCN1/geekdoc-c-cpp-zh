
```cpp
// C++ program to demonstrate Implementation
// of Inheritance
#include <bits/stdc++.h>
using namespace std;

// Base Class
class Parent {
public:
    int id_p;
};

// Sub class inheriting from Base Class(Parent)
class Child : public Parent {
public:
    int id_c;
};

// main function
int main()
{
    Child obj1;

    // An object of class child has all data members
    // and member functions of class parent
    obj1.id_c = 7;
    obj1.id_p = 91;
    cout << "Child id is "<< obj1.id_c << endl;
    cout << "Parent id is "<< obj1.id_p << endl;

    return 0;
}
```

### Output

```text
Child id is 7
Parent id is 91
```

In the above program the ‘Child’ class is publicly inherited from the ‘Parent’ class so the public data members of the class ‘Parent’ will also be inherited by the class ‘Child’.

## Modes of Inheritance

- Public mode: If we derive a sub class from a public base class. Then the public member of the base class will become public in the derived class and protected members of the base class will become protected in derived class. Private members of the base class will never get inherited in sub class.
- Protected mode: If we derive a sub class from a Protected base class. Then both public member and protected members of the base class will become protected in derived class. Private members of the base class will never get inherited in sub class.
- Private mode: If we derive a sub class from a Private base class. Then both public member and protected members of the base class will become Private in derived class. Private members of the base class will never get inherited in sub class.

The below table summarizes the above three modes and shows the access specifier of the members of base class in the sub class when derived in public, protected and private modes:

| Base Class | Public Mode | Private Mode | Protected Mode |
| :--- | :--- | :--- | :--- |
| Private | Not Inherited | Not Inherited | Not Inherited |
| Protected | Protected | Private | Protected |
| Public | Public | Private | Protected |

## Types of Inheritance in C++

### Single Inheritance

**Single Inheritance:** In single inheritance, a class is allowed to inherit from only one class. i.e. one sub class is inherited by one base class only.

![](img/a731e61117de9fb6458a81831effc8ca_214_0.png)

**Syntax:**

```cpp
class subclass_name : access_mode base_class
{
//body of subclass
};
```

### Multiple Inheritance

```cpp
// C++ program to explain
// Single inheritance
#include <iostream>
using namespace std;

// base class
class Vehicle {
public:
Vehicle()
{
cout << "This is a Vehicle" << endl;
}
};

// sub class derived from two base classes
class Car: public Vehicle{
};

// main function
int main()
{

// creating object of sub class will
// invoke the constructor of base classes
Car obj;
return 0;
}
```

### Output

```text
This is a Vehicle
```

Multiple Inheritance: Multiple Inheritance is a feature of C++ where a class can inherit from more than one classes. i.e one sub class is inherited from more than one base classes.

![](img/a731e61117de9fb6458a81831effc8ca_215_0.png)

### Syntax

```cpp
class subclass_name : access_mode base_class1, access_mode base_class2, ....
{
//body of subclass
};
```

Here, the number of base classes will be separated by a comma (‘,’) and access mode for every base class must be specified.

### Multiple Inheritance

```cpp
// C++ program to explain
// multiple inheritance
#include <iostream>
using namespace std;

// first base class
class Vehicle {
public:
    Vehicle()
    {
        cout << "This is a Vehicle" << endl;
    }
};

// second base class
class FourWheeler {
public:
    FourWheeler()
    {
        cout << "This is a 4 wheeler Vehicle" << endl;
    }
};

// sub class derived from two base classes
class Car: public Vehicle, public FourWheeler {
};

// main function
int main()
{
    // creating object of sub class will
    // invoke the constructor of base classes
    Car obj;
    return 0;
}
```

### Output

```text
This is a Vehicle
This is a 4 wheeler Vehicle
```

Please visit this link to learn multiple inheritance in details.

### Multilevel Inheritance

In this type of inheritance, a derived class is created from another derived class.

![](img/a731e61117de9fb6458a81831effc8ca_216_0.png)

### Multiple Inheritance

Multiple Inheritance is a feature of some object-oriented computer programming languages in which an object or class can inherit characteristics and features from more than one parent object or parent class.

```cpp
// C++ program to implement
// Multilevel Inheritance
#include <iostream>
using namespace std;

// base class
class Vehicle
{
    public:
    Vehicle()
    {
        cout << "This is a Vehicle" << endl;
    }
};

// class fourwheeler: public Vehicle
class fourwheeler: public Vehicle
{
    public:
    fourwheeler()
    {
        cout<<"Objects with 4 wheels are vehicles"<<endl;
    }
};

// sub class derived from two base classes
class Car: public fourwheeler
{
    public:
    Car()
    {
        cout<<"Car has 4 Wheels"<<endl;
    }
};

// main function
int main()
{
//creating object of sub class will
//invoke the constructor of base classes
Car obj;
return 0;
}
```

### Output

![](img/a731e61117de9fb6458a81831effc8ca_217_0.png)

### Hierarchical Inheritance

**Hierarchical Inheritance**: In this type of inheritance, more than one sub class is inherited from a single base class. i.e. more than one derived class is created from a single base class.

![](img/a731e61117de9fb6458a81831effc8ca_217_1.png)

```cpp
// C++ program to implement
// Hierarchical Inheritance
#include <iostream>
using namespace std;

// base class
class Vehicle
{
  public:
    Vehicle()
    {
      cout << "This is a Vehicle" << endl;
    }
};

// first sub class
class Car: public Vehicle
{
};

// second sub class
class Bus: public Vehicle
{
};

// main function
int main()
{
  // creating object of sub class will
  // invoke the constructor of base class
  Car obj1;
  Bus obj2;
  return 0;
}
```

### Output

```text
This is a Vehicle
This is a Vehicle
```

### Hybrid (Virtual) Inheritance

**Hybrid (Virtual) Inheritance:** Hybrid Inheritance is implemented by combining more than one type of inheritance. For example: Combining Hierarchical inheritance and Multiple Inheritance.

Below image shows the combination of hierarchical and multiple inheritance:

![](img/a731e61117de9fb6458a81831effc8ca_219_0.png)

```cpp
// C++ program for Hybrid Inheritance
#include <iostream>
using namespace std;
// base class
class Vehicle
{
    public:
    Vehicle()
    {
        cout << "This is a Vehicle" << endl;
    }
};
//base class Fare
class Fare
{
    public:
    Fare()
    {
        cout<<"Fare of Vehicle\n";
    }
};
// first sub class
class Car: public Vehicle
{
};
// second sub class
class Bus: public Vehicle, public Fare
{
};
// main function
int main()
{
    // creating object of sub class will
    // invoke the constructor of base class
    Bus obj2;
    return 0;
}
```

### Output

```text
This is a Vehicle
Fare of Vehicle
```

## Base & Derived Classes

A class can be derived from more than one classes, which means it can inherit data and functions from multiple base classes. To define a derived class, we use a class derivation list to specify the base class(es). A class derivation list names one or more base classes and has the form:

class derived-class: access-specifier base-class

Where access-specifier is one of public, protected, or private, and base-class is the name of a previously defined class. If the access-specifier is not used, then it is private by default.

Consider a base class Shape and its derived class Rectangle as follows:

```cpp
#include <iostream>

using namespace std;

// Base class
class Shape {
public:
    void setWidth(int w) {
        width = w;
    }

    void setHeight(int h) {
        height = h;
    }
protected:
    int width;
    int height;
};
```

```cpp
// Derived class
class Rectangle: public Shape {
public:
    int getArea() {
        return (width * height);
    }
};
```

```cpp
int main(void) {
    Rectangle Rect;
    Rect.setWidth(5);
    Rect.setHeight(7);
    // Print the area of the object.
    cout << "Total area: " << Rect.getArea() << endl;
    return 0;
}
```

When the above code is compiled and executed, it produces the following result:
