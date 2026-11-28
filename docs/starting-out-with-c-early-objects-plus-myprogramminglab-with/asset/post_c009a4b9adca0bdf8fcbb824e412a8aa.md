
These. One is a member function named length, which returns the length of the string stored in a string object. The following code demonstrates this:

```
cout << city.length() << endl; // This prints 7
cout << state.length() << endl; // This prints 8
```

These statements both call the same member function, but in each case it works with the object's own data. The data stored in city is a string of length 7. The data stored in state is a string of length 8.

It is important to note that in order to create and use string objects, we do not need to know anything about how the string class is implemented. We just have to know what kind of data it can hold and what functions we can call to operate on the data.

## Creating Your Own Class

To create your own class, you must write a class declaration. Here is the general format of a class declaration.

```
class ClassName       // Class declaration begins with
{                     // the key word class and a name.
    Declarations for class member variables
    and member functions go here.
};                    // Notice the required semicolon.
```

![](img/9245f44394d422ccff065269d9e9978e_438_0.png)

We will learn how to implement a class by building one step by step. Our example will be the simple Circle class depicted in Figure 7-1. The first step is to determine what member variables and member functions the class should have. In this case we have determined, as already described, that the class needs a member variable to hold the circle's radius and two member functions: setRadius and getArea.

> NOTE: This information, along with other design information, is sometimes expressed using visual modeling tools that are part of an object-oriented modeling “language” known as the Unified Modeling Language, or UML. Figure 7-1 illustrated a commonly used type of UML diagram called a class diagram. You will see more examples of these later in this chapter, and more detailed examples can be found in Appendix F (Using UML in Class Design).

Once the class has been designed, the next step is to write the class declaration. This tells the compiler what the class includes. Here is the declaration for our circle class. Notice that the class name begins with a capital letter. Although this is not strictly required, it is conventional to always begin class names with an uppercase letter.

```
class Circle
{
    private:
        double radius;

    public:
        void setRadius(double r)
        {
            radius = r;
        }

        double getArea()
        {
            return 3.14 * pow(radius, 2);
        }
};
```

### Access Specifiers

The class declaration looks very much like Figure 7-1 with the addition of the actual code for each member function and two key words, `private` and `public`. These are called _access specifiers_ because they designate who can access various members of the class. Notice that each access specifier is followed by a colon. A public member variable can be accessed by functions outside the class, and a public member function can be called by functions outside the class. A private member variable, on the other hand, can only be accessed by a function that is a member of the same class, and a private member function can only be called by other functions that are members of the class. If we had omitted the words `public` and `private` altogether, everything would have defaulted to being private. This would not have been very useful because then, except in special circumstances, no functions outside the class could ever use the class.

In our `Circle` class, the member variable `radius` is declared to be private, and the member functions are declared to be public. This is common. Member data is usually made private to safeguard it. Public functions are then created to allow carefully controlled access to this data from outside the class. For now, all our class member variables will be declared as private and all our member functions will be declared as public. Later you will see cases where private member functions are used.

![](img/9245f44394d422ccff065269d9e9978e_439_0.png)

> **NOTE:** If a program statement outside a class attempts to access a private member, a compiler error will result. Later you will learn how outside functions may be given special permission to access private class members.

### Placement of private and public Members

It does not matter whether we list the private or public members first. In fact, it is not even required that all members of the same access specification be declared together. Both examples below are legal declarations of the `Circle` class.

```cpp
class Circle
{
public:
   void setRadius(double r)
   { radius = r; }

   double getArea()
   { return 3.14 * pow(radius, 2); }

private:
   double radius;
};

class Circle
{
public:
   void setRadius(double r)
   { radius = r; }

private:
   double radius;

public:
   double getArea()
   { return 3.14 * pow
      (radius, 2); }
};
```

However, most programmers consider it more orderly to separate private and public members, and most instructors prefer that you do this. In this text we follow the standard practice of listing private members first, followed by the public members, as shown in the initial `Circle` declaration.

## 7.4 Creating and Using Objects

**CONCEPT:** Objects are instances of a class. They are created with a definition statement after the class has been declared.

A class declaration is similar to the blueprint for a house. The blueprint itself is not a house, but is a detailed description of a house. When we use the blueprint to build an actual house, we could say we are constructing an instance of the house described by the blueprint. If we wish, we can construct several identical houses from the same blueprint. Each house is a separate instance of the house described by the blueprint. This idea is illustrated in Figure 7-3.

### Figure 7-3

Blueprint that describes a house.

![](img/9245f44394d422ccff065269d9e9978e_440_0.png)

Instances of the house described by the blueprint.

![](img/9245f44394d422ccff065269d9e9978e_440_1.png)

A class declaration serves a similar purpose. It describes what the objects created from the class will look like when they are constructed. Each object created from it is called an *instance* of the class, and defining a class object is called *instantiating* the class.

Class objects for classes you define are created with simple definition statements, just like objects of classes defined in header files and just like variables. For example, the following statement defines `circle1` and `circle2` to be two objects of the `Circle` class:

```
Circle circle1,
       circle2;
```

They are two distinct instances of the `Circle` class, with different memory assigned to hold the values stored in their member variables.

### Accessing an Object's Members

Public members of a class object are accessed with the dot operator. You saw this in the previous section when we called the length function for the string object city with the following statement:

```
cout << city.length() << endl;
```

The following statements call the setRadius function of circle1 and circle2.

```
circle1.setRadius(1.0); // This sets circle1's radius to 1.0
circle2.setRadius(2.5); // This sets circle2's radius to 2.5
```

Notice that member functions, just like regular functions, can be passed arguments when they are called if they have been defined to accept arguments. We defined setRadius to accept one double argument.

As mentioned earlier, an object's member variables are usually declared to be private. However, if one were declared to be public, it also could be accessed from outside the class by using the dot operator. If the circle class radius variable was public, we could just set it like this:

```
circle1.radius = 1.0;
circle2.radius = 2.5;
```

Now that the radii have been set, we can call the getArea member function to return the area of the Circle objects:

```
cout << "The area of circle1 is " << circle1.getArea() << endl;
cout << "The area of circle2 is " << circle2.getArea() << endl;
```

Program 7-1 is a complete program that demonstrates the Circle class. Notice the statements to create and use Circle objects are in main, not in the class declaration.

```
Program 7-1

1 // This program demonstrates a simple class.
2
3 #include <iostream>
4 #include <cmath>
5 using namespace std;
6
7 // Circle class declaration
8 class Circle
9 { private:
10    double radius;
11
12 public:
13    void setRadius(double r)
14    { radius = r; }
15
16    double getArea()
17    { return 3.14 * pow(radius, 2); }
18 };
```
