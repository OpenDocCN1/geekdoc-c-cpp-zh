
```cpp
// *****************************************************
// DRIVER for class Entry
// This program tests the constructors and return functions
// *****************************************************

#include <iostream>
#include "Entry.h"
#include <string>
using namespace std;

int main ()
{
    Entry entry1("Sally", "Jane", "Smith", 12, 20, 0);
    Entry entry2("Mary", "Beth", "Jones", 10, 30, 0);

    cout << "Entry 1: " << entry1.GetNameStr() << " "
         << entry1.GetTimeStr() << endl;
    cout << "Entry 2: " << entry2.GetNameStr() << " "
         << entry2.GetTimeStr() << endl;

    return 0;
}
```

When we try to run this simple program, we get the following error:

# error: multiple definition of 'enum RelationType'

How can that be? There is only one copy of file RelationType.h, but it is included in both TimeOfDay and Name. As a consequence, the preprocessor thinks RelationType is defined more than once. This happens often, so we have to tell the preprocessor to include file RelationType.h only if it hasn't been included before. The widely used solution to this problem is to write

```
#ifndef RELATION
#define RELATION
enum RelationType {BEFORE, SAME, AFTER};
#endif
```

The lines beginning with # are directives to the preprocessor. RELATION (or any identifier you wish to use) is a preprocessor identifier, not a C++ program identifier. In effect, these directives say: If the preprocessor identifier RELATION has not already been defined, then

- 1. Define RELATION as an identifier known to the preprocessor, and
- 2. Let the declaration of the enum RelationType pass through to the compiler.

If a subsequent #include "RelationType.h" is encountered, the test #ifndef RELATION will fail. The declaration will not pass through to the compiler a second time.

The multiple definition error has now been resolved, but there is another error:

```
Error : illegal operand
Entry.cpp line 33
return "" + time.GetHours() + ":" + time.GetMinutes();
```

What could be wrong with this statement? We just created a string out of a string, an integer value, a colon, and another integer value. We have used concatenation to build strings since Chapter 2. Numbers are converted to strings for output. What's different about this statement? The C++ system automatically converts integers to strings for output, but there is no type cast from integers to strings anywhere except for output.

To create a string including integers, we could write it out to a file and then read it back in as a string. This approach would work, but it would be extremely time-consuming (disk access is more than a million times slower than memory access). Fortunately, the designers of the C++ language realized that there might be times when a conversion from integer to string would be useful. Thus they created a class called stringstream, which allows us to write values to a string as if we were writing them to a file. Because the data is not actually sent to a file but rather is kept in memory, the conversion is completed quickly.

We declare an object of class ostringstream, and use the insertion operator (<<) to send the integers to the object. To get them back as a string, we use the str member function of class ostringstream. Here is the corrected version of GetTimeStr, using an object of class ostringstream, followed by the output

```
#include <sstream> // ostrstream
string Entry::TimeStr() const
// This function makes use of class sstream to create and return
// a string containing numeric values
{
string outStr;
ostringstream tempOut; // Declare an ostrstream

if (time.GetHours() < 10)
tempOut << '0';
tempOut << time.GetHours() << ":";
if (time.GetMinutes() < 10)
tempOut << '0';
tempOut << time.GetMinutes() << ":";
if (time.GetSeconds() < 10)
tempOut << '0';
tempOut << time.GetSeconds();
outStr = tempOut.str();
return outStr;
}
```

Once this function is inserted, the driver produces this output:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_864_0.png)

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_865_0.png)

- 1. 12.7.1 What is composition? (p. 639)
- 2. 12.7.2 Does C++ require a special language notation for composition? (p. 639)
- 3. 12.7.3 What must we use to construct an object that is declared within another class that is dependent on information provided by the constructor of that class? (p. 641)
- 4. 12.7.4 Which preprocessor directives are used to avoid multiple inclusion? (p. 642)

## 12.8 UML Diagrams

It can be difficult to understand the operation of an application just by looking at the written documentation. When many classes are interacting, keeping track of their relationships involves building a mental picture. Before long, we start drawing diagrams just to keep everything straight. Perhaps we use boxes to represent classes, and lines between them to represent collaborations (classes calling methods in other classes). Inside the boxes, we make notes about the classes. Then we start using solid and dashed lines to indicate different kinds of collaboration. Eventually, we have a diagram that captures all of the important structural information about the application. The trouble is, no one else knows what our diagram means! If programmers used a common set of symbols, then they could read one another's diagrams.

The Unified Modeling Language (UML) is just such a collection of symbols. It was developed specifically for diagramming object-oriented applications. Even though it has the word language in its name, UML is not a programming language; it is just a collection of graphical symbols. It is unified in the sense that it is made up from a combination of three different sets of symbols that were in use prior to its development. Each of those earlier conventions had its own strengths and weaknesses, so UML was created to provide a single set of symbols incorporating all of their best features.

The UML symbols are divided into subsets that are used for different purposes. There are UML diagrams for documenting just about every aspect of programming, from analyzing the problem to deploying the code on customer's computers. You could take an entire course in drawing UML diagrams!

We begin by looking at the simplest form of diagrams: the Class diagram.

### Diagramming a Class

A class is represented in UML by a box that's divided into three sections. The top section holds the name of the class, the middle section lists its attributes (the data members of the class), and the bottom section lists responsibilities (methods). Here's a UML diagram of the **TimeOfDay** class:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_866_0.png)

As you can see, the diagram lists the attributes and their types in the middle section. The minus sign in front of each attribute is shorthand for **private**. UML uses + to mean **public**. You can see that all of **TimeOfDay**'s responsibilities are listed in the bottom section, showing parameters and return types for value-returning methods. As you can also see by the plus signs, **TimeOfDay**'s functions are all **public**.

### Diagramming Composition of Classes

When a class contains an instance of another class, such as the **Name** class field contained in the **Entry** class, we draw a solid diamond at the end of the line next to the containing class. (We just show the constructor as an example responsibility—in a proper UML diagram, all of the responsibilities would be

![](img/bd41361c8cd4e736eeb035c1237fbe0f_867_0.png)

This is how UML documents composition. The class with the solid diamond is composed of (among other things) an instance of the class at the other end of the arrow. Notice that the name of the instance (**name**) is indicated beside the arrow.

### QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_867_1.png)

- 12.8.1 What is UML used for? (p. 644)
- 12.8.2 What symbols are used to represent public data and private data in a UML diagram? (p. 644)

## Problem-Solving Case Study

### Create an Array of Name Objects

**PROBLEM**: As a first pass of an appointment book, you decide to create a 24-hour listing of names organized by their associated hour. You have a file of entry data that needs to be converted to this form and then it printed.

**INPUT**: The file of values that can be used to make **Entry** objects.

**OUTPUT**: The hour of the day and the associated name, ordered by hour.

**DISCUSSION**: We can read the data for an entry object, get the hour associated with the object, and use it as an index into the array. **FIGURE 12.11** describes this structure.
