
## Program 15-6

```cpp
// This program demonstrates abstract base
// classes and pure virtual functions.
#include <iostream>
#include <memory>
#include <vector>
using namespace std;

class Shape
{
protected:
    int posX, posY;
public:
    virtual void draw() const = 0;
    void setPosition(int pX, int pY)
    {
        posX = pX;
        posY = pY;
    }
};

class Rectangle : public Shape
{
public:
    virtual void draw() const
    {
        cout << "Drawing rectangle at " << posX << " "
             << posY << endl;
    }
};

class Hexagon : public Shape
{
public:
    virtual void draw() const
    {
        cout << "Drawing hexagon at " << posX << " "
             << posY << endl;
    }
};

int main()
{
    // Create vector of pointers to Shapes of various types
    vector<shared_ptr<Shape>> shapes
    {
        make_shared<Hexagon>(),
        make_shared<Rectangle>(),
        make_shared<Hexagon>()
    };
    // Set positions of all the shapes
    int posX = 5, posY = 15;
    for (int k = 0; k < shapes.size(); k++)
    {
        shapes[k]->setPosition(posX, posY);
        posX += 10;
        posY += 10;
    }

    // Draw all the shapes at their positions
    for (int j = 0; j < shapes.size(); j++)
    {
        shapes[j]->draw();
    }
    return 0;
}
```

## Program Output

```
Drawing hexagon at 5 15
Drawing rectangle at 15 25
Drawing hexagon at 25 35
```

Program 15-6 affords another demonstration of dynamic binding and polymorphism. Consider in particular the statement
`shapes[j]->draw();`

which is executed a number of different times in the loop
```
for (int j = 0; j < shapes.size(); j++)
{
    shapes[j]->draw();
}
```

The first time the statement is executed, it invokes the draw function on a hexagon object, while the second time, it invokes the draw function on a rectangle object. Because the two draw functions are in different classes, they produce different behavior.

Remember the following points about abstract base classes and pure virtual functions:

- When a class contains a pure virtual function, it is an abstract base class.
- Abstract base classes cannot be instantiated.
- Pure virtual functions are declared with the = 0 notation and have no body or definition.
- Pure virtual functions must be overridden in derived classes that need to be instantiated.

## Checkpoint

- 15.1 Explain the difference between static binding and dynamic binding.
- 15.2 Are virtual functions statically bound or dynamically bound?

### 15.3 What will the following program display?

```cpp
#include <iostream>
#include <memory>
using namespace std;
class First
{
protected:
    int a;
public:
    First(int x = 1) { a = x; }
    int getVal() const { return a; }
};
class Second : public First
{
private:
    int b;
public:
    Second(int y = 5) { b = y; }
    int getVal() const { return b; }
};
int main()
{
    shared_ptr<First> object1 = make_shared<First>();
    shared_ptr<Second> object2 = make_shared<Second>();
    cout << object1->getVal() << endl;
    cout << object2->getVal() << endl;
    return 0;
}
```

### 15.4 What will the following program display?

```cpp
#include <iostream>
#include <memory>
using namespace std;
class First
{
protected:
    int a;
public:
    First(int x = 1) { a = x; }
    void twist() { a *= 2; }
    int getVal() { twist(); return a; }
};
class Second : public First
{
private:
    int b;
public:
    Second(int y = 5) { b = y; }
    void twist() { b *= 10; }
};
int main()
{
    shared_ptr<First> object1 = make_shared<First>();
    shared_ptr<Second> object2 = make_shared<Second>();
    cout << object1->getVal() << endl;
    cout << object2->getVal() << endl;
    return 0;
}
```

### 15.5 What will the following program display?

```cpp
#include <iostream>
#include <memory>
using namespace std;
class First
{
protected:
    int a;
public:
    First(int x = 1) { a = x; }
    virtual void twist() { a *= 2; }
    int getVal() { twist(); return a; }
};
class Second : public First
{
private:
    int b;
public:
    Second(int y = 5) { b = y; }
    virtual void twist() { b *= 10; }
};
int main()
{
    shared_ptr<First> object1 = make_shared<First>();
    shared_ptr<Second> object2 = make_shared<Second>();
    cout << object1->getVal() << endl;
    cout << object2->getVal() << endl;
    return 0;
}
```

### 15.6 What will the following program display?

```cpp
#include <iostream>
#include <memory>
using namespace std;
class Base
{
protected:
    int baseVar;
public:
    Base(int val = 2) { baseVar = val; }
    int getVar() const { return baseVar; }
};
class Derived : public Base
{
private:
    int deriVar;
public:
    Derived(int val = 100) { deriVar = val; }
    int getVar() const { return deriVar; }
};
int main()
{
    shared_ptr<Base> optr = make_shared<Derived>();
    cout << optr->getVar() << endl;
    return 0;
}
```

### 15.7 How can you tell from looking at a class declaration that a virtual member function is pure?

### 15.8 What makes an abstract class different from other classes?

### 15.9 Examine the following classes. The table lists the variables that are members of the Third class (some are inherited). Complete the table by filling in the access specification each member will have in the Third class. Write “inaccessible” if a member is inaccessible to the Third class.

```cpp
class First
{
private:
    int a;
protected:
    double b;
public:
    long c;
};
```

```cpp
class Second : protected First
{
private:
    int d;
protected:
    double e;
public:
    long f;
};
```

```cpp
class Third : public Second
{
private:
    int g;
protected:
    double h;
public:
    long i;
};
```

| Member Variable | Access Specification in Third class |
|---|---|
| a | |
| b | |
| c | |
| d | |
| e | |
| f | |
| g | |
| h | |
| i | |

## 15.4 Focus on Object-Oriented Programming: Composition versus Inheritance

### CONCEPT: Inheritance should model an “is–a” relation, rather than a “has–a” relation, between the derived and base classes.

![](img/b0fd593dc94af7459b788a558d2ae110_1003_0.png)

Class inheritance in an object-oriented language should be used to model the fact that the type of the derived class is a special case of the type of the base class. Actually, a class can be considered to be the _set_ of all objects that can be created from it. Because the derived class is a special case of the base class, the set of objects that correspond to the derived class will be a _subset_ of the set of objects that correspond to the base class. Thus, every object of the derived class is also an object of the base class. In other words, each derived class object _is a_ base class object.

Class composition occurs whenever a class contains an object of another class as one of its member variables. Composition was discussed in Chapter 11, where it was pointed out that composition models a _has-a_ relation between classes.

Because a derived class inherits all the members of its base class, a derived class effectively contains an object of its base class. As a result, it is possible to use inheritance where a correct design would call for composition. As an example, consider a program that needs to represent data for a person, say the person’s name and street address. The street address might consist of two lines:

123 Main Street
Hometown, 12345

Now suppose we had a class for representing a street address:

```cpp
class StreetAddress
{
   private:
      string line1, line2;
   public:
      void setLine1(string);
      void setLine2(string);
      string getLine1();
      string getLine2();
};
```

Because a person’s data has a name and a street address, the proper formulation of a class to represent a person’s data would use composition in the following way:

```cpp
class PersonData
{
   private:
      string name;
      StreetAddress address;
   public:
      ...
};
```

We have left off the rest of the class declaration for PersonData because we don't need it for our purposes.

It is possible to define this class using inheritance instead of composition. For example, we could define a class PersonData1 as follows:

```cpp
class PersonData1:public StreetAddress
{
   private:
      string name;
   public:
      ...
};
```

While this new definition would compile correctly, it is conceptually the wrong thing to do because it regards a person's data as a special kind of StreetAddress, which it is not. This type of conceptual error in design can result in a program that is confusing to understand and difficult to maintain. It is a good design practice to prefer composition to inheritance whenever possible. One reason is that inheritance breaks the encapsulation of the base class by exposing the base class's protected members to the methods of the derived class.

Let us next consider an example where it makes sense to use inheritance rather than composition. Suppose that we have a class Dog that represents the set of all dogs. Assuming that each Dog object has a member variable weight of type double and a member function void bark(), we might have the following class:

```cpp
class Dog
{
   protected:
      double weight;
   public:
      Dog(double w)
      { weight = w; }
      virtual void bark() const
      {
         cout << "I am dog weighing "
         << weight << " pounds." << endl;
      }
};
```

The class also has a constructor to allow Dog objects to be initialized. Note that we have declared the bark() member function as virtual to allow it to be overridden in a derived class.

Suppose that we need to have a class that represents the set of all sheep dogs. Since every sheep dog is also a dog, it makes sense to derive the new SheepDog class from the Dog class. That way, a SheepDog object will inherit every member of the Dog class. In addition to having every characteristic that every dog has, a sheep dog can be expected to have other characteristics peculiar to sheep dogs, for example, an integer member numberSheep that indicates the maximum number of sheep the dog is trained to herd. In addition, a sheep dog might have a way of barking different from that of a generic dog, perhaps one adapted to the tending of sheep. This is accounted for by overriding the bark() member function of the Dog class.
