
## 9.9 Default Memberwise Assignment

The assignment operator (=) can be used to assign an object to another object of the same class. By default, such assignment is performed by memberwise assignment (also called copy assignment)—each data member of the object on the right of the assignment operator is assigned individually to the same data member in the object on the left of the assignment operator. Figures 9.13–9.14 define a Date class. Line 18 of Fig. 9.15 uses default memberwise assignment to assign the data members of Date object date1 to the corresponding data members of Date object date2. In this case, the month member of date1 is assigned to the month member of date2, the day member of date1 is assigned to the day member of date2 and the year member of date1 is assigned to the year member of date2. [Caution: Memberwise assignment can cause serious problems when used with a class whose data members contain pointers to dynamically allocated memory; we discuss these problems in Chapter 10 and show how to deal with them.]

```
// Fig. 9.13: Date.h
// Date class declaration. Member functions are defined in Date.cpp.
#ifndef DATE_H
#define DATE_H

// class Date definition
class Date
{
public:
explicit Date( int = 1, int = 1, int = 2000 ); // default constructor
void print();
private:
unsigned int month;
unsigned int day;
unsigned int year;
}; // end class Date
#endif
```

**Fig. 9.13** | Date class declaration.

```
// Fig. 9.14: Date.cpp
// Date class member-function definitions.
#include <iostream>
#include "Date.h" // include definition of class Date from Date.h
using namespace std;

// Date constructor (should do range checking)
Date::Date( int m, int d, int y )
: month( m ), day( d ), year( y )
{ } // end constructor Date
```

**Fig. 9.14** | Date class member-function definitions. (Part 1 of 2).

```
// print Date in the format mm/dd/yyyy
void Date::print()
{
cout << "date1 = " << day << '/' << month << '/' << year;
} // end function print
```

**Fig. 9.14** | Date class member-function definitions. (Part 2 of 2)

```
// Fig. 9.15: fig09_15.cpp
// Demonstrating that class objects can be assigned
// to each other using default memberwise assignment.
#include <iostream>
#include "Date.h" // include definition of class Date from Date.h
using namespace std;

int main()
{
Date date1( 7, 4, 2004 );
Date date2; // date2 defaults to 1/1/2000

cout << "date1 = ";
date1.print();
cout << "\ndate2 = ";
date2.print();

date2 = date1; // default memberwise assignment

cout << "\n\nAfter default memberwise assignment, date2 = ";
date2.print();
cout << endl;
} // end main

```

```
date1 = 7/4/2004
date2 = 1/1/2000
After default memberwise assignment, date2 = 7/4/2004
```

**Fig. 9.15** | Class objects can be assigned to each other using default memberwise assignment.

Objects may be passed as function arguments and may be returned from functions. Such passing and returning is performed using pass-by-value by default—a copy of the object is passed or returned. In such cases, C++ creates a new object and uses a copy constructor to copy the original object's values into the new object. For each class, the compiler provides a default copy constructor that copies each member of the original object into the corresponding member of the new object. Like memberwise assignment, copy constructors can cause serious problems when used with a class whose data members contain pointers to dynamically allocated memory. Chapter 10 discusses how to define customized copy constructors that properly copy objects containing pointers to dynamically allocated memory.

## 9.10 const Objects and const Member Functions

Let's see how the principle of least privilege applies to objects. Some objects need to be modifiable and some do not. You may use keyword const to specify that an object is not modifiable and that any attempt to modify the object should result in a compilation error. The statement

```
const Time noon( 12, 0, 0 );
```

declares a const object noon of class Time and initializes it to 12 noon. It's possible to instantiate const and non-const objects of the same class.

> **Software Engineering Observation 9.8** Attempts to modify a const object are caught at compile time rather than causing execution-time errors.

> **Performance Tip 9.3** Declaring variables and objects const when appropriate can improve performance—compilers can perform optimizations on constants that cannot be performed on non-const variables.

C++ disallows member function calls for const objects unless the member functions themselves are also declared const. This is true even for get member functions that do not modify the object. This is also a key reason that we declare as const all member-functions that do not modify the objects on which they're called.

As you saw starting with class GradeBook in Chapter 3, a member function is specified as const both in its prototype by inserting the keyword const after the function's parameter list and, in the case of the function definition, before the left brace that begins the function body.

> **Common Programming Error 9.2** Defining as const a member function that modifies a data member of the object is a compilation error.

> **Common Programming Error 9.3** Defining as const a member function that calls a non-const member function of the class on the same object is a compilation error.

> **Common Programming Error 9.4** Invoking a non-const member function on a const object is a compilation error.

An interesting problem arises for constructors and destructors, each of which typically modifies objects. A constructor must be allowed to modify an object so that the object can be initialized properly. A destructor must be able to perform its termination housekeeping chores before an object's memory is reclaimed by the system. Attempting to declare a constructor or destructor const is a compilation error. The "constness" of a const object is enforced from the time the constructor complete initialization of the object until that object's destructor is called.

### Using const and Non-const Member Functions

The program of Fig. 9.16 uses class Time from Figs. 9.4–9.5, but removes const from function printStandard’s prototype and definition so that we can show a compilation error. We instantiate two Time objects—non-const object wakeup (line 7) and const object noon (line 8). The program attempts to invoke non-const member functions setHour (line 13) and printStandard (line 20) on the const object noon. In each case, the compiler generates an error message. The program also illustrates the three other member-function combinations on objects—a non-const member function on a non-const object (line 11), a const member function on a non-const object (line 15) and a const member function on a const object (lines 17–18). The error messages generated for non-const member functions called on a const object are shown in the output window.

```
// Fig. 9.16: fig09_16.cpp
// const objects and const member functions.
#include "Time.h" // include Time class definition

int main()
{
   Time wakeup( 6, 45, 0 ); // non-constant object
   const Time noon( 12, 0, 0 ); // constant object

   // OBJECT MEMBER FUNCTION
   wakeup.setHour( 18 ); //: non-const non-const
   noon.setHour( 12 ); //: const non-const

   wakeup.getHour(); //: non-const const
   noon.getMinute(); //: const const
   noon.printUniversal(); //: const const

   noon.printStandard(); //: const non-const
} // end main
```

```
C:\examples\cch09\Fig09_16\fig09_16.cpp(13) : error C2662:
'Time::setHour' : cannot convert 'this' pointer from 'const Time' to
'Time &'
Conversion loses qualifiers

C:\examples\cch09\Fig09_16\fig09_16.cpp(20) : error C2662:
'Time::printStandard' : cannot convert 'this' pointer from 'const Time' to
'Time &'
Conversion loses qualifiers
```

**Fig. 9.16** const objects and const member functions.

A constructor must be a non-const member function, but it can still be used to initialize a const object (Fig. 9.16, line 8). Recall from Fig. 9.5 that the Time constructor’s definition calls another non-const member function—setTime—to perform the initialization of a Time object. Invoking a non-const member function from the constructor call as part of the initialization of a const object is allowed.
