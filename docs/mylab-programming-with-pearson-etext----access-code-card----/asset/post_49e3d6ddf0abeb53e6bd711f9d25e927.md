
A common problem with multiple inheritance is that each of the base classes might contain data members or member functions that have the same name. This can lead to ambiguity problems when you attempt to compile. Consider the multiple-inheritance example (Figs. 23.7–23.11). Class Base1 (Fig. 23.7) contains one protected int data member—value (line 20), a constructor (lines 10–13) that sets value and public member function getData (lines 15–18) that returns value.

```
Fig. 23.7: Base1.h
Definition of class Base1
#ifndef BASE1_H
#define BASE1_H

class Base1 definition
class Base1
{
public:
   Base1( int parameterValue )
      : value( parameterValue )
   { } // end Base1 constructor

   int getData() const
   {
      return value;
   } // end function getData

protected:
   int value; // inherited by derived class
}; // end class Base1

#endif // BASE1_H
```

Fig. 23.7 | Demonstrating multiple inheritance—Base1.h.

Class Base2 (Fig. 23.8) is similar to class Base1, except that its protected data is a char named letter (line 20). Like class Base1, Base2 has a public member function getData, but this function returns the value of char data member letter.

```
Fig. 23.8: Base2.h
Definition of class Base2
#ifndef BASE2_H
#define BASE2_H

class Base2 definition
class Base2
{
public:
   Base2( char characterData )
      : letter( characterData )
   { } // end Base2 constructor

   char getData() const
   {
      return letter;
   } // end function getData
protected: // accessible to derived classes
   char letter; // inherited by derived class
}; // end class Base2

#endif // BASE2_H
```

Fig. 23.8 | Demonstrating multiple inheritance—Base2.h.

Class Derived (Figs. 23.9–23.10) inherits from both class Base1 and class Base2 through multiple inheritance. Class Derived inherits a private data member of type double named real (Fig. 23.9, line 20), a constructor to initialize all the data of class Derived and a public member function getReal that returns the value of double variable real.

```
Fig. 23.9: Derived.h
Definition of class Derived which inherits
multiple base classes (Base1 and Base2).
#ifndef DERIVED_H
#define DERIVED_H

#include <iostream>
#include "Base1.h"
#include "Base2.h"
using namespace std;

// class Derived definition
class Derived : public Base1, public Base2
{
friend ostream &operator<<( ostream &, const Derived & );
public:
   Derived( int, char, double );
   double getReal() const;
private:
   double real; // derived class's private data
}; // end class Derived

#endif // DERIVED_H
```

Fig. 23.9 | Demonstrating multiple inheritance—Derived.h.

```
Fig. 23.10: Derived.cpp
Member-function definitions for class Derived
#include "Derived.h"

// constructor for Derived calls constructors for
// class Base1 and class Base2.

// use member initializers to call base-class constructors
Derived::Derived( int integer, char character, double double1 )
   : Base1( integer ), Base2( character ), real( double1 ) {}

// return real
double Derived::getReal() const
{
   return real;
} // end function getReal

// display all data members of Derived
ostream &operator<<( ostream &output, const Derived &derived )
{
   output << " Integer: " << derived.value << "\n Character: "
      << derived.letter << "\nReal number: " << derived.real;
   return output; // enables cascaded calls
} // end operator<<
```

Fig. 23.10 | Demonstrating multiple inheritance—Derived.cpp.

To indicate multiple inheritance (in Fig. 23.9) we follow the colon (:) after class Derived with a comma-separated list of base classes (line 13). In Fig. 23.10, notice that constructor Derived explicitly calls base-class constructors for each of its base classes—Base1 and Base2—using the member-initializer syntax (line 9). The base-class constructors are called in the order that the inheritance is specified, not in the order in which their constructors are mentioned. Also, if the base-class constructors are not explicitly called in the member-initializer list, their default constructors will be called implicitly.

The overloaded stream insertion operator (Fig. 23.10, lines 18–23) uses its second parameter—a reference to a Derived object—to display a Derived object's data. This operator function is a friend of Derived, so operator<< can directly access all of class Derived's protected and private members, including the protected data member value (inherited from class Base1), protected data member letter (inherited from class Base2) and private data member real (declared in class Derived).

Now let's examine the main function (Fig. 23.11) that tests the classes in Figs. 23.7–23.10. Line 11 creates Base1 object base1 and initializes it to the int value 10. Line 12 creates Base2 object base2 and initializes it to the char value 'Z'. Line 13 creates Derived object derived and initializes it to contain the int value 7, the char value 'A' and the double value 3.5.

```
Fig. 23.11: fig23_11.cpp
Driver for multiple-inheritance example.
#include <iostream>
#include "Base1.h"
#include "Base2.h"
#include "Derived.h"
using namespace std;

int main()
{
   Base1 base1( 10 ); // create Base1 object
   Base2 base2( 'Z' ); // create Base2 object
   Derived derived( 7, 'A', 3.5 ); // create Derived object

   // print data members of base-class objects
   cout << "Object base1 contains integer " << base1.getData()
      << "\nObject base2 contains character " << base2.getData()
      << "\n\nObject derived contains:\n" << derived << "\n\n";

   // print data members of derived-class object
   // scope resolution operator resolves getData ambiguity
   cout << "Data members of Derived can be accessed individually:"
      << "\n\n Integer: " << derived.Base1::getData()
      << "\n Character: " << derived.Base2::getData()
      << "\n Real number: " << derived.getReal() << "\n\n";
   cout << "Derived can be treated as an object of either base class:\n";

   // treat Derived as a Base1 object
   Base1 *base1Ptr = &derived;
   cout << "base1Ptr->getData() yields " << base1Ptr->getData() << "\n";

   // treat Derived as a Base2 object
   Base2 *base2Ptr = &derived;
   cout << "base2Ptr->getData() yields " << base2Ptr->getData() << endl;
} // end main
```

Fig. 23.11 | Demonstrating multiple inheritance.

Object base1 contains integer 10
Object base2 contains character Z
Object derived contains:
Integer: 7
Character: A
Real number: 3.5

Data members of Derived can be accessed individually:
Integer: 7
Character: A
Real number: 3.5

Derived can be treated as an object of either base class:
base1Ptr->getData() yields 7
base2Ptr->getData() yields A

Lines 16–18 display each object's data values. For objects base1 and base2, we invoke each object's getData member function. Even though there are two getData functions in this example, the calls are not ambiguous. In line 16, the compiler knows that base1 is an object of class Base1, so class Base1's getData is called. In line 17, the compiler knows that base2 is an object of class Base2, so class Base2's getData is called. Line 18 displays the contents of object derived using the overloaded stream insertion operator.

## Resolving Ambiguity Issues That Arise When a Derived Class Inherits Member Functions of the Same Name from Multiple Base Classes

Lines 22–25 output the contents of object derived again by using the getData member functions of class Derived. However, there is an ambiguity problem, because this object contains two getData functions, one inherited from class Base1 and one inherited from class Base2. This problem is easy to solve by using the scope resolution operator. The expression derived.Base1::getData() gets the value of the variable inherited from class Base1 (i.e., the int variable named value) and derived.Base2::getData() gets the value of the variable inherited from class Base2 (i.e., the char variable named letter). The double value in real is printed without ambiguity with the call derived.getReal()—there are no other member functions with that name in the hierarchy.

## Demonstrating the Is-A Relationships in Multiple Inheritance

The is-a relationships of single inheritance also apply in multiple-inheritance relationships. To demonstrate this, line 29 assigns the address of object derived to the Base1 pointer base1Ptr. This is allowed because an object of class Derived is an object of class Base1. Line 30 invokes Base1 member function getData via base1Ptr to obtain the value of only the Base1 part of the object derived. Line 33 assigns the address of object derived to the Base2 pointer base2Ptr. This is allowed because an object of class Derived is an object of class Base2. Line 34 invokes Base2 member function getData via base2Ptr to obtain the value of only the Base2 part of the object derived.

## 23.8 Multiple Inheritance and virtual Base Classes

In Section 23.7, we discussed multiple inheritance, the process by which one class inherits from two or more classes. Multiple inheritance is used, for example, in the C++ standard library to form class basic_iostream (Fig. 23.12).

![](img/0310f3cd20c160f0738f75124d000f05_990_0.png)

Fig. 23.12 | Multiple inheritance to form class basic_iostream.

Class basic_ios is the base class for both basic_istream and basic_ostream, each of which is formed with single inheritance. Class basic_iostream inherits from both basic_istream and basic_ostream. This enables class basic_iostream objects to provide the functionality of basic_istreams and basic_ostreams. In multiple-inheritance hierarchies, the inheritance described in Fig. 23.12 is referred to as diamond inheritance. Because classes basic_istream and basic_ostream each inherit from basic_ios, a potential problem exists for basic_iostream. Class basic_istream could contain two copies of the members of class basic_ios—one inherited via class basic_istream and one
