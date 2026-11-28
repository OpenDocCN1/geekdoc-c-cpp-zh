
class Student : public Person
{
private:
    Discipline major;
    Person *advisor;
public:
    Student(string sname, Discipline d, Person *adv)
        : Person(sname)
    {
        major = d;
        advisor = adv;
    }
    void setMajor(Discipline d) { major = d; }
    Discipline getMajor() const { return major; }
    void setAdvisor(Person *p) { advisor = p; }
    Person *getAdvisor() const { return advisor; }
};

class Faculty : public Person
{
private:
    Discipline department;
public:
    Faculty(string fname, Discipline d) : Person(fname)
    {
        department = d;
    }
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment() const { return department; }
};

class TFaculty : public Faculty
{
private:
    string title;
public:
    TFaculty(string fname, Discipline d, string title)
        : Faculty(fname, d)
    {
        setTitle(title);
    }
    void setTitle(string title) { this->title = title; }

    // Override getName()
    string getName() const
    {
        return title + " " + Person::getName();
    }
};

Here are other examples of assigning derived class pointers to base classes:

```cpp
Person *ptp;
TFaculty *ptf;
// Pointer to Derived class is assigned to Base class
// pointer
ptp = new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr.");
// Assigning a base class pointer to a derived class
// pointer requires a typecast
ptf = static_cast<TFaculty *>(ptp);
```

In this section of code, the new operator returns a pointer to the derived class TFaculty, which is assigned to the base class pointer ptp. The base class pointer ptp is then assigned to ptf using a type cast.

These type compatibility rules apply in two other cases. A function that is declared as taking a pointer to a base class will accept a pointer to a derived class object as an actual parameter. Also, a function that declares a return type of a pointer to a particular class C may actually return a pointer to an object of a class derived from C.

### Using Type Casts with Base Class Pointers

We have seen that a pointer to a particular class C may actually be pointing an object of a class derived from C. In this case, the class type of the pointer will be different from the class type of the object, and C++ defaults to using the class of the pointer to determine access to the members of the object. As an example, consider the statement

```cpp
Person *pPerson = new Faculty("Donald Knuth", COMPUTER_SCIENCE);
```

Even though this assignment is legal, it does not make the pointer pPerson aware of additional members of the Faculty class that are not in the Person class. Consequently, an attempt to access members of the Faculty class through pPerson, such as

```cpp
pPerson->setDepartment(BIOLOGY); // compiler error!
```

is rejected by the compiler. If we do know that pPerson actually points to a Faculty object, we can use a type cast to get the compiler to accept the statement:

```cpp
static_cast<Faculty *>(pPerson)->setDepartment(BIOLOGY);
```

The type cast informs the compiler that pPerson is actually pointing to a Faculty object derived from the Person base class. Alternatively, we can first cast pPerson to a pointer to Faculty, and then use the new pointer:

```cpp
Faculty *pFaculty = static_cast<Faculty *>(pPerson);
pFaculty->setDepartment(BIOLOGY);
```

In general, a pointer to a base class that actually points to a derived class object must first be appropriately cast before the additional features of the derived class can be used.

Recall from Chapter 11 that a derived class may override member functions that are defined in its base class. When a pointer to a base class is being used to access a member function that has been overridden by the derived class, the default C++ behavior is to use the version of the function that is defined in the class of the pointer rather than in the class of the object. For example, the code

```cpp
Person *pp = new TFaculty("Indiana Jones", ARCHEOLOGY);
```

sets pp, which is a pointer to the base class Person, to point to a TFaculty object. Note that TFaculty overrides the getName function defined in Person. In executing the statement

```cpp
cout << pp->getName();
```

the compiler is not aware that the actual class type of the object is TFaculty. The compiler sees the class type of the pointer and assumes that the class type of the object is the same as that of the pointer. Therefore, it calls the version of getName defined in the Person class. Program 15-1 illustrates these concepts.

### Program 15-1

```cpp
// This program demonstrates type compatibility within
// an inheritance hierarchy.
#include "inheritance4.h"
#include <iostream>
using namespace std;

int main()
{
    Person *pp;
    Faculty *pf;
    TFaculty *ptf;
    ptf = new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr.");

    // Calling getName through a pointer to TFaculty uses
    // the version of getName in TFaculty
    cout << "Get name through a pointer to TFaculty: ";
    cout << ptf->getName() << endl;

    // Assignment of derived to base needs no cast
    pf = ptf;

    // Calling getName through a pointer to Faculty uses the
    // version of getName in Faculty
    cout << "Get name through a pointer to Faculty: ";
    cout << pf->getName() << endl;

    // Assignment of derived to base needs no cast
    pp = ptf;

    // Derived class members can be accessed using a cast
    cout << "Get name through a cast to pointer to TFaculty: ";
    cout << static_cast<TFaculty *>(pp)->getName() << endl;

    // Assignment from base to derived needs a cast
    TFaculty *ptf1;
    ptf1 = static_cast<TFaculty *>(pp);

    // Access getName through a pointer to TFaculty
    cout << "Get name through a pointer to TFaculty: ";
    cout << ptf1->getName();

    return 0;
}
```

### Program 15-1 (continued)

### Program Output

Get name through a pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to Faculty: Indiana Jones
Get name through a cast to pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to TFaculty: Dr. Indiana Jones

## 15.2 Polymorphism and Virtual Member Functions

CONCEPT: Virtual functions allow the most specific version of a member function in an inheritance hierarchy to be selected for execution. Virtual functions make polymorphism possible.

![](img/34e6087a6b084e502c9233c5b61bc3ee_965_0.png)

A piece of code is said to be polymorphic if executing the code with different types of data produces different behavior. For example, a function would be called polymorphic if it executes differently when it is passed different types of parameters.

To illustrate polymorphism, consider the following program. The program creates an array of (pointers to) Person objects of type Student, Faculty, and TFaculty. It then prints the names in all the objects using the same code. Because an array can only hold elements of one type, we must use an array of pointers to the base class.

### Program 15-2

```cpp
// This exhibits the default non-polymorphic behavior of C++.
#include "inheritance4.h"
#include <iostream>
using namespace std;

int main()
{
   // Create an array of pointers to Person objects
   const int NUM_PEOPLE = 5;
   Person *arr[NUM_PEOPLE] =
   {
      new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr."),
      new Student("Thomas Cruise", COMPUTER_SCIENCE, NULL),
      new Faculty("James Stock", BIOLOGY),
      new TFaculty("Sharon Rock", BIOLOGY, "Professor"),
      new TFaculty("Nicole Eweman", ARCHEOLOGY, "Dr.")
   };
   // Print the names of the Person objects
   for (int k = 0; k < NUM_PEOPLE; k++)
   {
      cout << arr[k]->getName() << endl;
   }
   return 0;
}
```

### Program 15-2 (continued)

### Program Output

Indiana Jones
Thomas Cruise
James Stock
Sharon Rock
Nicole Eweman

Notice that the program calls the `Person` version of the `getName` function for all objects in the array, even though the `TFaculty` objects have their own, more specialized version. This code is obviously not polymorphic, for it executes the same member function for each object, regardless of its type. In other words, it does not behave differently for different types of objects.

To better understand what is happening, we need to take a closer look at each of the five calls

`arr[k]->getName()`

used to retrieve the name to be printed. In each of these calls, a pointer `arr[k]` to the base class `Person` is used to invoke the `getName` function in objects of different derived classes. Some of these classes, like `TFaculty`, override `getName` to provide a more specialized version of that function. When `arr[k]` is pointing to a `TFaculty` object, the compiler must choose between the `getName` defined in `Person`, the class of the pointer, and the `getName` defined in `TFaculty`, the class that the object actually belongs to. The default C++ behavior is to use the class type of the pointer rather than that of the object to determine which version of an overridden function to call.

The scenario of invoking a member function of a derived class object through a base class pointer is a common occurrence in object-oriented programming. Let us say that we have a base class `B` with a member function `mfun()` and a base class pointer `ptr` that is pointing to an object of a derived class `D`.

```cpp
class B
{
public:
    void mfun()
    {
        cout << "Base class version";
    }
};
class D : public B
{
public:
    void mfun()
    {
        cout << "Derived class version";
    }
};
B *ptr = new D();
```
