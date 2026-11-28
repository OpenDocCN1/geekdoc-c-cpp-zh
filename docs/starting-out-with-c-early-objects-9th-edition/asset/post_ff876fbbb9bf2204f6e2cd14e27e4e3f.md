
## Program 15-3 (continued)

```cpp
// Print the names of the Person objects
for (int k = 0; k < people.size(); k++)
{
   cout << people[k]->getName() << endl;
}
return 0;
}
```

### Program Output

Dr. Indiana Jones
Thomas Cruise
James Stock
Professor Sharon Rock
Dr. Nicole EWeman

## Dynamic and Static Binding

The compiler is said to *bind* the name of a function when it selects the code that should be executed when the function name is invoked. In other words, the compiler binds the name to a function definition when the function is called.

*Static binding* happens at compile time and binds the name to a fixed function definition, which is then executed each time the name is invoked. For example, in Program 15-2, of the previous section, the compiler used static binding to bind `getName` in the statement

```cpp
for (int k = 0; k < people.size(); k++)
{
   cout << people[k]->getName() << endl;
}
```

to the definition of `getName` in the `Person` class.

In static binding, the compiler uses type information available at compile time. If the code is operating on objects of different classes within an inheritance hierarchy, the only type information available to the compiler will be the base class pointer type used to access all the objects. Consequently, static binding will always use the base class version of a member function.

In contrast, *dynamic binding* occurs at run time. Dynamic binding works only if the compiler can determine at run time the exact class that a subclass object belongs to. The compiler then uses this run-time type information to call the version of the function defined in that class. To make dynamic binding possible, the compiler stores run-time type information in every object of a class with a virtual function. Dynamic binding always uses the version of the member function in the actual class of the object, regardless of the class of the pointer used to access the object.

More information on dynamic binding and run-time type information can be found in Appendix K on the book's companion website.

## C++ 11's override and final Keywords

C++ 11 introduces the override keyword to help prevent subtle errors when overriding virtual functions. For example, can you find the mistake in Program 15-4?

```cpp
// This program has a subtle error related to virtual functions.
#include <iostream>
#include <memory>
using namespace std;

class Base
{
   public:
      virtual void functionA(int arg) const
      { cout << "This is Base::functionA" << endl; }
};

class Derived : public Base
{
   public:
      virtual void functionA(long arg) const
      { cout << "This is Derived::functionA" << endl; }
};

int main()
{
   // Base pointer b points to a Derived class object.
   shared_ptr<Base> b = make_shared<Derived>();

   // Call virtual functionA through Base pointer.
   b->functionA(99);

   return 0;
}
```

This is Base::functionA

In this program, a Base class pointer b is pointing to a Derived class object. Because the functionA is virtual, we expect that the call to functionA through b will call the Derived class version. This is not the case, however, as you can see from the program's output. The reason is that the two functions have different parameter types, so functionA in the Derived class does not override functionA in the Base class. The function in the base class takes an int argument, but the one in the derived class takes a long argument. So, functionA in the Derived class merely overloads functionA in the Base class.

To make sure that a member function in a derived class overrides a virtual member function in a base class, you can place the override keyword just after the derived class's function prototype (or the function header, if the function is written inline). The override keyword tells the compiler that the function is supposed to override a function in the base class. It will cause a compiler error if the function does not actually override any functions. Program 15-5 demonstrates how Program 15-4 can be fixed so that the Derived class function does in fact override the Base class function. Notice in line 16 that we have changed the parameter in the Derived class function to int, and we have added the override keyword to the function header.

## Program 15-5

```cpp
1 // This program demonstrates the override keyword.
2 #include <iostream>
3 #include <memory>
4 using namespace std;
5
6 class Base
7 {
8 public:
9 virtual void functionA(int arg) const
10 { cout << "This is Base::functionA" << endl; }
11 };
12
13 class Derived : public Base
14 {
15 public:
16 virtual void functionA(int arg) const override
17 { cout << "This is Derived::functionA" << endl; }
18 };
19
20 int main()
21 {
22 // Base pointer b points to a Derived class object.
23 shared_ptr<Base> b = make_shared<Derived>();
24 // Call virtual functionA through Base pointer.
25 b->functionA(99);
26
27 return 0;
28 }
```

### Program Output

This is Derived::functionA

## Preventing a Member Function from Being Overridden

In some derived classes, you might want to make sure that a virtual member function cannot be overridden any further down the class hierarchy. When a member function is declared with the final keyword, it cannot be overridden in a derived class. The following member function prototype is an example that uses the final keyword:

```cpp
virtual void message() const final;
```

If a derived class attempts to override a final member function, the compiler generates an error.

## Abstract Base Classes and Pure Virtual Functions

**CONCEPT:** Abstract classes and pure virtual functions can be used to define an interface that must be implemented by derived classes.

It is often convenient to have a base class for an inheritance hierarchy that defines a member function that must be implemented in every derived class but cannot be implemented by the base class itself because the details needed for a reasonable implementation can only be found in the derived classes. If this is the case, the C++ language permits the programmer to declare the function a _pure virtual function_, that is, a member function for which the class provides no implementation. The C++ way of declaring a pure virtual function is to put the expression = 0 in the class declaration where the body of the function would otherwise have gone. For example, if a member function void draw() is being declared pure virtual, then its declaration in its class looks like

```cpp
void draw() = 0;
```

A pure virtual function is sometimes called an _abstract_ function, and a class with at least one pure virtual function is called an _abstract_ class. The C++ compiler will not allow you to instantiate an abstract class. Abstract classes can only be subclassed: That is, you can only use them as base classes from which to derive other classes.

A class derived from an abstract class inherits all functions in the base class and will itself be an abstract class unless it overrides all the abstract functions it inherits. The usefulness of abstract classes lies in the fact that they define an interface that will then have to be supported by objects of all classes derived from it.

You can think of an abstract class as a class that has no instances other than those that belong to some subclass. There are many examples of abstract classes in real life. For example, in the animal kingdom, the class “Animal” of all animals is an abstract class. There are no instances of animals that do not actually belong to some subclass. There are animals that are dogs, or chickens, or foxes, but there are no animals that are just animals.

Consider a graphics system that consists of a collection of shapes that must be drawn at certain locations on the screen. Each shape object would have some member variables to keep track of its position and a member function for drawing the shape at the right position. The different shapes supported by the system might include rectangles, hexagons, and others. Because a rectangle is a shape and a hexagon is a shape, it makes sense to have a Shape class and have both Rectangle and Hexagon be classes derived from Shape. The Shape class will have a member function setPosition for setting the position of the shape, as well as a member function draw for drawing the shape. However, because Shape is an abstract class (there is no shape that is just a “shape”; it must be a rectangle, a hexagon, a triangle, or other) the logic for drawing a particular shape must be delegated to an appropriate subclass. Thus, the draw() function cannot have an implementation in the Shape class and must be made a pure virtual function.

Program 15-6 shows a Shape class with two derived classes: Rectangle and Hexagon. The class declares a pure virtual function draw() that is implemented by its two subclasses. The main function maintains a collection of Shape objects using a vector of pointers.
