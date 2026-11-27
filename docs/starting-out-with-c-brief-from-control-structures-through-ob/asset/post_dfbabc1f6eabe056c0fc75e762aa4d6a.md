
When a member function is defined in the declaration of a class, it is called an *inline function*. Notice that because the function definitions are part of the class, there is no need to use the scope resolution operator and class name in the function header.

Notice that the getWidth, getLength, and getArea functions are declared inline, but the setWidth and setLength functions are not. They are still defined outside the class declaration. The following listing shows the implementation file for the revised Rectangle class. (This file is also stored in the Student Source Code Folder Chapter 13\Rectangle Version 2.)

```
11      public:
12      void setWidth(double);
13      void setLength(double);
14
15      double getWidth() const
16      { return width; }
17
18      double getLength() const
19      { return length; }
20
21      double getArea() const
22      { return width * length; }
23      };
24      #endif
```

### Contents of Rectangle.cpp (Version 2)

```
1      // Implementation file for the Rectangle class.
2      // In this version of the class, the getWidth, getLength,
3      // and getArea functions are written inline in Rectangle.h.
4      #include "Rectangle.h"   // Needed for the Rectangle class
5      #include <iostream>    // Needed for cout
6      #include <cstdlib>     // Needed for the exit function
7      using namespace std;
8
9      //************************************************************
10     //* setWidth sets the value of the member variable width.   *
11     //************************************************************
12
13     void Rectangle::setWidth(double w)
14     {
15        if (w >= 0)
16           width = w;
17        else
18        {
19           cout << "Invalid width\n";
20           exit(EXIT_FAILURE);
21        }
22     }
23
24     //************************************************************
25     //* setLength sets the value of the member variable length.   *
26     //************************************************************
```

```
28 void Rectangle::setLength(double len)
29 {
30   if (len >= 0)
31      length = len;
32   else
33   {
34      cout << "Invalid length\n";
35      exit(EXIT_FAILURE);
36   }
37 }
```

## Inline Functions and Performance

A lot goes on “behind the scenes” each time a function is called. A number of special items, such as the function’s return address in the program and the values of arguments, are stored in a section of memory called the stack. In addition, local variables are created and a location is reserved for the function’s return value. All this overhead, which sets the stage for a function call, takes precious CPU time. Although the time needed is minuscule, it can add up if a function is called many times, as in a loop.

Inline functions are compiled differently than other functions. In the executable code, inline functions aren’t “called” in the conventional sense. In a process known as inline expansion, the compiler replaces the call to an inline function with the code of the function itself. This means that the overhead needed for a conventional function call isn’t necessary for an inline function, and can result in improved performance. Because the inline function’s code can appear multiple times in the executable program, however, the size of the program can increase.¹

### Checkpoint

- 13.6 Why would you declare a class’s member variables private?
- 13.7 When a class’s member variables are declared private, how does code outside the class store values in, or retrieve values from, the member variables?
- 13.8 What is a class specification file? What is a class implementation file?
- 13.9 What is the purpose of an include guard?
- 13.10 Assume the following class components exist in a program:
  - BasePay class declaration
  - BasePay member function definitions
  - Overtime class declaration
  - Overtime member function definitions
  - In what files would you store each of these components?
- 13.11 What is an inline member function?

* Because inline functions cause code to increase in size, they can decrease performance on systems that use paging.
† Writing a function inline is a request to the compiler. The compiler will ignore the request if inline expansion is not possible or practical.

## 13.7 Constructors

CONCEPT: A constructor is a member function that is automatically called when a class object is created.

A constructor is a member function that has the same name as the class. It is automatically called when the object is created in memory, or instantiated. It is helpful to think of constructors as initialization routines. They are very useful for initializing member variables or performing other setup operations.

To illustrate how constructors work, look at this Demo class declaration:

```
class Demo
{
public:
   Demo(); // Constructor
};

Demo::Demo()
{
   cout << "Welcome to the constructor!\n";
}
```

The class Demo only has one member: a function also named Demo. This function is the constructor. When an instance of this class is defined, the function Demo is automatically called. This is illustrated in Program 13-5.

### Program 13-5

```
// This program demonstrates a constructor.
#include <iostream>
using namespace std;

// Demo class declaration.
class Demo
{
public:
   Demo(); // Constructor
};

Demo::Demo()
{
   cout << "Welcome to the constructor!\n";
}

//********************************************************
// Function main. *
//********************************************************
int main()
{
   Demo demoObject; // Define a Demo object;

   cout << "This program demonstrates an object\n";
   cout << "with a constructor.\n";
   return 0;
}
```

**Program Output**
Welcome to the constructor!
This program demonstrates an object
with a constructor.

Notice that the constructor's function header looks different than that of a regular member function. There is no return type—not even void. This is because constructors are not executed by explicit function calls and cannot return a value. The function header of a constructor's external definition takes the following form:

```
ClassName::ClassName(ParameterList)
```

In the general format, *ClassName* is the name of the class and *ParameterList* is an optional list of parameter variable declarations.

In Program 13-5, `demoObject`'s constructor executes automatically when the object is defined. Because the object is defined before the `cout` statements in function `main`, the constructor displays its message first. Suppose we had defined the `Demo` object between two `cout` statements, as shown here.

```
cout << "This is displayed before the object is created.\n";
Demo demoObject; // Define a Demo object.
cout << "\nThis is displayed after the object is created.\n";
```

This code would produce the following output:

```
This is displayed before the object is created.
Welcome to the constructor!
This is displayed after the object is created.
```

This simple demo example illustrates when a constructor executes. More importantly, you should understand why a class should have a constructor. A constructor's purpose is to initialize an object's attributes. Because the constructor executes as soon as the object is created, it can initialize the object's data members to valid values before those members are used by other code. It is a good practice to always write a constructor for every class.

For example, the Rectangle class that we looked at earlier could benefit from having a constructor. A program could define a Rectangle object and then use that object to call the getArea function before any values were stored in width and length. Because the width and length member variables were not initialized, the function would return garbage. The following code shows a better version of the Rectangle class, equipped with a constructor. The constructor initializes both width and length to 0.0. (These files are stored in the Student Source Code Folder Chapter 13\Rectangle Version 3.)

### Contents of Rectangle.h (Version 3)

```
1 // Specification file for the Rectangle class
2 // This version has a constructor.
3
4 #ifndef RECTANGLE_H
5 #define RECTANGLE_H
6
7 class Rectangle
8 {
9    private:
10     double width;
11     double length;
12    public:
13     Rectangle();      // Constructor
14     void setWidth(double);
15     void setLength(double);
16
17     double getWidth() const
18     { return width; }
19
20     double getLength() const
21     { return length; }
22
23     double getArea() const
24     { return width * length; }
25 };
26 #endif
```

### Contents of Rectangle.cpp (Version 3)

```
1 // Implementation file for the Rectangle class.
2 // This version has a constructor.
3 #include "Rectangle.h"   // Needed for the Rectangle class
4 #include <iostream>      // Needed for cout
5 #include <cstdlib>       // Needed for the exit function
6 using namespace std;
7
8 //******************************
9 //* The constructor initializes *
10 //* width and length to 0.0.    *
11 //******************************
12
13 Rectangle::Rectangle()
14 {
15    width = 0.0;
16    length = 0.0;
17 }
```
