
## 5.2. C++ CLASSES AND OBJECTS

### Key Notes

The classes are the most important feature of C++ that leads to Object Oriented programming. Class is a user defined data type, which holds its own data members and member functions, which can be accessed and used by creating instance of that class.

The variables inside class definition are called as data members and the functions are called member functions.

For example: Class of birds, all birds can fly and all they have wings and beaks. So here flying is a behavior and wings and beaks are part of their characteristics. And there are many different birds in this class with different names but they all possess this behavior and characteristics.

Similarly, class is just a blueprint, which declares and defines characteristics and behavior, namely data members and member functions respectively. And all objects of this class will share these characteristics and behavior.

### More about Classes

- Class name must start with an uppercase letter (Although this is not mandatory). If class name is made of more than one word, then first letter of each word must be in uppercase. Example,

class Study, class Study Tonight etc

- Classes contain data members and member functions, and the access of these data members and variables depends on the access specifiers (discussed in next section).

- Class's member functions can be defined inside the class definition or outside the class definition.

- Classes in C++ are similar to structures in C, the only difference being, class defaults to private access control, whereas structure defaults to public.

- All the features of OOPS, revolve around classes in C++. Inheritance, Encapsulation, Abstraction etc.

- Objects of a class hold separate copies of data members. We can create as many objects of a class as we need.

- Classes do possess more characteristics, like we can create abstract classes, immutable classes, all this we will study later.

### Learning Objectives

- How to define a class in C++?

- Syntax to define object in C++

- How to access data member and member function in C++?

### Definition

Programming Language is a formal language that specifies a set of instructions that can be used to produce various kinds of output.

The main purpose of C++ programming is to add object orientation to the C programming language and classes are the central feature of C++ that supports object-oriented programming and are often called user-defined types.

A class is used to specify the form of an object and it combines data representation and methods for manipulating that data into one neat package. The data and functions within a class are called members of the class.

### C++ Class Definitions

When you define a class, you define a blueprint for a data type. This doesn't actually define any data, but it does define what the class name means, that is, what an object of the class will consist of and what operations can be performed on such an object.

A class definition starts with the keyword class followed by the class name; and the class body, enclosed by a pair of curly braces. A class definition must be followed either by a semicolon or a list of declarations. For example, we defined the Box data type using the keyword class as follows:

```
class Box {
public:
    double length; // Length of a box
    double breadth; // Breadth of a box
    double height; // Height of a box
};
```

The keyword public determines the access attributes of the members of the class that follow it. A public member can be accessed from outside the class anywhere within the scope of the class object. You can also specify the members of a class as private or protected which we will discuss in a sub-section.

### Define C++ Objects

A class provides the blueprints for objects, so basically an object is created from a class. We declare objects of a class with exactly the same sort of declaration that we declare variables of basic types. Following statements declare two objects of class Box:

```
Box Box1;        // Declare Box1 of type Box
Box Box2;        // Declare Box2 of type Box
```

Both of the objects Box1 and Box2 will have their own copy of data members.

### Accessing the Data Members

The public data members of objects of a class can be accessed using the direct member access operator (.). Let us try the following example to make the things clear:

```
#include <iostream>
using namespace std;

class Box {
   public:
      double length;    // Length of a box
      double breadth;   // Breadth of a box
      double height;    // Height of a box
};

int main () {
   Box Box1;           // Declare Box1 of type Box
   Box Box2;           // Declare Box2 of type Box
   double volume = 0.0;   // Store the volume of a box here

   /* box 1 specification */
   Box1.height = 5.0;
   Box1.length = 6.0;
   Box1.breadth = 7.0;

   /* box 2 specification */
   Box2.height = 10.0;
   Box2.length = 12.0;
   Box2.breadth = 13.0;

   /* volume of box 1 */
   volume = Box1.height * Box1.length * Box1.breadth;
   cout << "Volume of Box1 : " << volume << endl;

   /* volume of box 2 */
   volume = Box2.height * Box2.length * Box2.breadth;
   cout << "Volume of Box2 : " << volume << endl;

   return 0;
}
```

![](img/a731e61117de9fb6458a81831effc8ca_224_0.png)

When the above code is compiled and executed, it produces the following result:

```
Volume of Box1 : 210
Volume of Box2 : 1568
```

It is important to note that private and protected members cannot be accessed directly using direct member access operator (.). We will learn how private and protected members can be accessed.

### Classes & Objects in Detail

So far, you have got very basic idea about C++ Classes and Objects. There are further interesting concepts related to C++ Classes and Objects which we will discuss in various sub-sections listed below:

| Concept | Description |
| :--- | :--- |
| Class member functions | A member function of a class is a function that has its definition or its prototype within the class definition like any other variable. |
| Class access modifiers | A class member can be defined as public, private or protected. By default members would be assumed as private. |
| Constructor & destructor | A class constructor is a special function in a class that is called when a new object of the class is created. A destructor is also a special function which is called when created object is deleted. |
| C++ copy constructor | The copy constructor is a constructor which creates an object by initializing it with an object of the same class, which has been created previously. |
| C++ friend functions | A friend function is permitted full access to private and protected members of a class. |
| C++ inline functions | With an inline function, the compiler tries to expand the code in the body of the function in place of a call to the function. |
| The this pointer in C++ | Every object has a special pointer this which points to the object itself. |
| Pointer to C++ classes | A pointer to a class is done exactly the same way a pointer to a structure is. In fact a class is really just a structure with functions in it. |
| Static members of a class | Both data members and function members of a class can be declared as static. |

### C++ Static Functions

Static member functions have a class scope and they do not have access to the ‘this’ pointer of the class. When a member is declared as static, a static member of class, it has only one data for the entire class even though there are many objects created for the class. The main usage of static function is when the **programmer** wants to have a function which is accessible even when the class is not instantiated.

### Defining Static Function

**Static function** is defined by using the keyword static before the member function that is to be declared as static function.

> Static Function is not visible outside of its translation unit, which is the object file it is compiled into.

### Syntax

```
1. static return_data_type function_name()
2. //Static function defined with keyword static
3. {
4. statement1;
5. //Statements for execution inside static function
6. statement2;
7. ...
8. ...
9. }
```

For example if a function exforsys returning nothing is to be declared as static function it is done as follows:

```
1. static void exforsys()
2. {
3. ... ;
4. ... ;
5. }
```

### Accessing Static Function

A normal member function is accessed using the object and an operator called the dot member access
