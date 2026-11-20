
member functions or even operations that act on objects of your classes using the standard C++ operators. You can define the class CBox, for example, so that the following statements work and have the meanings you want them to have:

```
CBox box1;
CBox box2;

if (box1 > box2)    // Fill the larger box
  box1.fill();
else
  box2.fill();
```

You could also implement operations as part of the CBox class for adding, subtracting or even multiplying boxes — in fact, almost any operation to which you could ascribe a sensible meaning in the context of boxes.

I'm talking about incredibly powerful medicine here, and it constitutes a major change in the approach that you can take to programming. Instead of breaking down a problem in terms of what are essentially computer-related data types (integer numbers, floating-point numbers, and so on) and then writing a program, you're going to be programming in terms of problem-related data types, in other words, classes. These classes might be named CEmployee, or CCowboy, or CCheese, or CChutney, each defined specifically for the kind of problem that you want to solve, complete with the functions and operators that are necessary to manipulate instances of your new types.

Program design now starts with deciding what new application-specific data types you need to solve the problem in hand and writing the program in terms of operations on the specifics that the problem is concerned with, be it CCoffins or CCowpokes.

## Terminology

I'll first summarize some of the terminology that I will be using when discussing classes in C++:

- A class is a user-defined data type.
- Object-oriented programming (OOP) is the programming style based on the idea of defining your own data types as classes, where the data types are specific to the domain of the problem you intend to solve.
- Declaring an object of a class type is sometimes referred to as instantiation because you are creating an instance of a class.
- Instances of a class are referred to as objects.
- The idea of an object containing the data implicit in its definition, together with the functions that operate on that data, is referred to as encapsulation.

When I get into the details of object-oriented programming, it may seem a little complicated in places, but getting back to the basics of what you're doing can often help to make things clearer, so always keep in mind what objects are really about. They are about writing programs in terms of the objects that are specific to the domain of your problem. All the facilities around classes in C++ are there to make this as comprehensive and flexible as possible. Let's get down to the business of understanding classes.

## UNDERSTANDING CLASSES

A class is a specification of a data type that you define. It can contain data elements that can either be variables of the basic types in C++, or of other user-defined types. The data elements of a class may be single data elements, arrays, pointers, arrays of pointers of almost any kind, or objects of other classes, so you have a lot of flexibility in what you can include in your data type. A class also can contain functions that operate on objects of the class by accessing the data elements that they include. So, a class combines both the definition of the elementary data that makes up an object and the means of manipulating the data that belongs to individual objects of the class.

The data and functions within a class are called members of the class. Oddly enough, the members of a class that are data items are called data members and the members that are functions are called function members or member functions. The member functions of a class are also sometimes referred to as methods; I will not use this term in this book, but keep it in mind, as you may see it used elsewhere. The data members are also referred to as fields, and this terminology is used with C++/CLI, so I will be using this terminology from time to time.

When you define a class, you define a blueprint for a data type. This doesn’t actually define any data, but it does define what the class name means, that is, what an object of the class will consist of and what operations can be performed on such an object. It’s much the same as if you write a description of the basic type double. This wouldn’t be an actual variable of type double, but a definition of how it’s made up and how it operates. To create a variable of a basic data type, you need to use a declaration statement. It’s exactly the same with classes, as you will see.

## Defining a Class

Take a look again at the class example mentioned earlier — a class of boxes. You defined the CBox data type using the keyword class as follows:

```cpp
class CBox
{
   public:
      double m_Length;    // Length of a box in inches
      double m_Width;     // Width of a box in inches
      double m_Height;    // Height of a box in inches
};
```

The name of the class appears following the class keyword, and the three data members are defined between the curly braces. The data members are defined for the class using the declaration statements that you already know and love, and the whole class definition is terminated with a semicolon. The names of all the members of a class are local to the class. You can therefore use the same names elsewhere in a program without causing any problems.

## Access Control in a Class

The public keyword determines the access attributes of the members of the class that follow it. Specifying the data members as public means that these members of an object of the class can be accessed anywhere within the scope of the class object to which they belong. You can also specify the members of a class as `private` or `protected`. If you omit the access specification altogether, the members have the default attribute, `private`. (This is the only difference between a class and a struct in C++ — the default access specifier for a struct is `public`.) You will look into the effects of all these keywords in a bit later.

Remember that all you have defined so far is a class, which is a data type. You haven't declared any objects of the class type. When I talk about accessing a class member, say `m_Height`, I'm talking about accessing the data member of a particular object, and that object needs to be defined somewhere.

## Declaring Objects of a Class

You declare objects of a class with exactly the same sort of declaration that you use to declare objects of basic types, so you could declare objects of the `CBox` class type with these statements:

```cpp
CBox box1;            // Declare box1 of type CBox
CBox box2;            // Declare box2 of type CBox
```

Both of the objects `box1` and `box2` will, of course, have their own data members. This is illustrated in Figure 7-4.

![](img/285328c3dc38864544b261ce1963585c_408_0.png)

The object name `box1` embodies the whole object, including its three data members. They are not initialized to anything, however — the data members of each object will simply contain junk values, so you need to look at how you can access them for the purpose of setting them to some specific values.

## Accessing the Data Members of a Class

You can refer to the data members of objects of a class using the **direct member selection operator** that you used to access members of a struct. So, to set the value of the data member `m_Height` of the object `box2` to, say, 18.0, you could write this assignment statement:

```cpp
box2.m_Height = 18.0;        // Setting the value of a data member
```

You can only access the data member in this way in a function that is outside the class, because the `m_Height` member was specified as having `public` access. If it wasn't defined as `public`, this statement would not compile. You'll see more about this shortly.

## TRY IT OUT Your First Use of Classes

Verify that you can use your class in the same way as the structure. Try it out in the following console application:

![](img/285328c3dc38864544b261ce1963585c_409_0.png)

```cpp
// Ex7_02.cpp
// Creating and using boxes
#include <iostream>
using std::cout;
using std::endl;

class CBox                                         // Class definition at global scope
{
   public:
   double m_Length;                                 // Length of a box in inches
   double m_Width;                                  // Width of a box in inches
   double m_Height;                                 // Height of a box in inches
};

int main()
{
   CBox box1;                                      // Declare box1 of type CBox
   CBox box2;                                      // Declare box2 of type CBox

   double BoxVolume(0.0);                          // Stores the volume of a box

   box1.m_Height = 18.0;                           // Define the values
   box1.m_Length = 78.0;                           // of the members of
   box1.m_Width = 24.0;                            // the object box1

   box2.m_Height = box1.m_Height - 10;             // Define box2
   box2.m_Length = box1.m_Length/2.0;              // members in
   box2.m_Width = 0.25*box1.m_Length;              // terms of box1

   // Calculate volume of box1
   boxVolume = box1.m_Height*box1.m_Length*box1.m_Width;

   cout << endl
        << " Volume of box1 = " << boxVolume;

   cout << endl
        << " box2 has sides which total "
        << box2.m_Height+ box2.m_Length+ box2.m_Width
        << " inches.";

   cout << endl
        << " A CBox object occupies "              // Display the size of a box in memory
        << sizeof box1 << " bytes.";

   cout << endl;
   return 0;
}
```
