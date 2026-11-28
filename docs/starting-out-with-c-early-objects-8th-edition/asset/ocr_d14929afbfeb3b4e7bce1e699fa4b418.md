Member functions of class objects can be called through a pointer. In particular, if ptr is a pointer to an object that has a member function fun(), then the function can be called with either one of these two (equivalent) expressions:

```
(*ptr).fun();
ptr->fun();
```

# Dynamic Allocation of Class Objects

Dynamically allocated class objects are used in programs that build and manage advanced data structures such as lists (studied in Chapter 17) and binary trees (studied in Chapter 19). The new operator is used to allocate such objects in the same way that it is used to allocate variables of other types. For example, the following statements allocate a single Rectangle object and set its dimensions

```
pRect = new Rectangle;
pRect->width = 10;
pRect->height = 3;
```

If Rectangle has a constructor that takes two integer parameters, then you can simultaneously allocate the object and invoke the constructor like this:

```
pRect = new Rectangle(10, 30);
```

Program 10-16 illustrates these concepts.

# Program 10-16

```
// This program uses pointers to dynamically allocate
// structures and class objects.
#include <iostream>
#include <string>
using namespace std;

// Person class
class Person
{
private:
   string name;
   int age;
public:
   Person(string namel, int agel)
   {
      name = namel;
      age = agel;
   }
   int getAge() { return age; }
   string getName(){ return name; }
};

// Rectangle structure
struct Rectangle
{
{
```