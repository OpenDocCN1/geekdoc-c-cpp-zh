
## Figure 7-1

![](img/c9f24889fd2f47832bbfd58a740f2229_650_0.png)

The member variable and the member functions are all members of the Circle object. They are bound together in a single unit. When an object needs to access one of its members, it passes the address of the object, a message is passed to the object telling it to perform the getArea function. Because getArea is a member of the Circle object, it automatically has access to the object's member variables. Therefore, there is no need to pass radius to the getArea function.

Not only do objects encapsulate associated data and functions, they also permit data hiding. Data hiding refers to an object's ability to hide its data from code outside the object. Only the object's member functions may directly access the object's data and make changes to the object's data. An object typically hides its data, but allows outside code to access it through some of its member functions. As Figure 7-2 illustrates, the object's member functions provide programming statements outside the object with a way to indirectly access the object's data.

## Figure 7-2

![](img/c9f24889fd2f47832bbfd58a740f2229_651_0.png)

When an object's internal data is hidden from outside code, and access to that data is restricted to the object's member functions, the data is said to be protected from accidental corruption. Encapsulation is the programming technique that causes the object does not need to know about the format or internal structure of the object's data. The code only needs to interact with the object's functions. When a programmer changes the internal structure of an object, he or she must make sure that the member functions are also modified so they will still properly operate on the data. These changes, however, are hidden from code outside the object. The way in which outside code interacts with the member functions does not change.

Earlier we used the automobile as an example of an abstract object that can be used without having to understand the details of how it works. You do not need to know how an engine, an ignition switch, steering wheel, gas pedal, brake pedal, and a gear selector. (Vehicles with manual transmissions also provide a clutch pedal.) If you want to drive an automobile, you only have to know how to operate the controls—the steering wheel to start the vehicle. You simply turn the key in the ignition switch. What happens internally is irrelevant to the driver. If you want to steer the auto to the left, you rotate the steering wheel left. The movements of all the linkages connecting the steering wheel to the front tires occur behind-the-scenes. It is not necessary to understand how the vehicle to perform one of the behind-the-scenes operations differently, the driver does not need to learn a new interface.

Because automobiles have simple user interfaces, they can be driven by people who have no knowledge of how they work. This is good for the makers of automobiles because it means more people are likely to become customers. It's good for the users of automobiles because they can learn just a few simple procedures and operate almost any vehicle.

These are also valid concerns in software development. A program is rarely written by only one person. Even the small programs you have created so far weren't written entirely by you. If you use the C++ iostream library, or objects like cin and cout, you are using code written by someone else. In the world of professional software development, programmers commonly work in teams, buy and sell their code, and collaborate on projects. With OOP, programmers can protect object data from being illegally tucked away "under the hood," but simple classes may not safeguard the object's algorithms and data.

## 7.3 Introduction to Classes

CONCEPT: In C++, the class is the construct primarily used to create objects.

A class is a programmer-defined data type that describes what an object of the class will look like when it is created. It consists of a set of variables and a set of functions. Here is the general format of a class definition:

```cpp
class ClassName
{
...
// the key word class and a
...
// Declarations for class member variables
// and member functions go here.
};
// Notice the reserved
```

### Creating a Class

We will learn how to implement a class by building one step by step. Our example will be the simple Circle class depicted in Figure 7.1. The first step is to determine what member variables and member functions the class should have. In this case we have determined as already stated that the Circle class needs a member variable to hold the circle's radius and two member functions: setRadius and getArea.

![](img/c9f24889fd2f47832bbfd58a740f2229_653_0.png)

> NOTE: This information, along with other design information, is sometimes expressed using a modeling tool known as the Unified Modeling Language, or UML. Appendix D on the student CD (Using UML in Class Design) shows how to do this.

Once the class has been designed, the next step to write the class declaration. This tells the compiler what the class includes. Here is the declaration for our Circle class. Notice that the class name begins with a capital letter. Although this is not strictly required, it is conventional to always begin class names with an uppercase letter.

```cpp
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

The class declaration looks very much like Figure 7-1 with the addition of two key words, `private` and `public`. These are called access specifiers, because they designate who can access various members of the class. Notice that each access specifier is followed by a colon. A public member of the class can be accessed from functions outside the class declaration. A private member can only be accessed by functions outside the class. A private member variable, on the other hand, can only be accessed by a function that is a member of the same class and a private member function can only be called by other functions that are members of the class. By default, everything in a class is private, so everything would have defaulted to being private. This would not have been very useful because then, except in special circumstances, no functions outside the class could ever use the class.

In our Circle class, the member variable radius is declared to be private and the member functions are declared to be public. This is common. Data is usually private and member functions are public. It is possible to make members private to allow carefully controlled access to this data from outside the class. For now, all our class member variables will be declared as private and all our member functions will be declared as public. Later you will see cases where private member functions are used.

![](img/c9f24889fd2f47832bbfd58a740f2229_654_0.png)

> NOTE: If a program statement outside a class attempts to access a private member, a compiler error will result. Later you will learn how outside functions may be given special permission to access private class members.

### Placement of private and public Members

It does not matter whether we list the private or public members first. In fact, it is not even required that all members of the same access specification be declared together. Both examples below are legal declarations of the Circle class.

```cpp
class Circle
{
public:
    void setRadius(double r);
    double getRadius();
private:
    double radius;
};
```

```cpp
class Circle
{
public:
    void setRadius(double r)
    {
        radius = r;
    }
    double getRadius()
    {
        return 3.14 * pow(radius, 2);
    }
private:
    double radius;
};
```

However, most programmers consider it more orderly and preferable to separate private and public members. In this text we follow the standard practice of listing private members together first, followed by the public members, as shown in the initial Circle declaration.

## 7.4 Introduction to Objects

CONCEPT: Objects are instances of a class. They are created with a definition statement after the class has been declared.
