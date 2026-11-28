
It now becomes

```cpp
Faculty(string fname, Discipline d) : Person(fname)
{
    department = d;
}
```

Notice that one of the arguments passed to the derived class constructor is passed to the base class constructor. In general, the argument passed to the base class constructor may be any expression and may involve any variables that are in scope at the point of the call to the derived class constructor. For example, a string literal, or even a global string variable, could have been passed as the argument to the Person constructor. If for example, it was desired that the name of a faculty member default to that of the ubiquitous “Dr. Staff,” the following constructor would be just what we want:

```cpp
Faculty(Discipline d) : Person("Staff")
{
    department = d;
}
```

In general, the base class constructor may take any number of parameters.

## Contents of inheritance2.h

```cpp
#include <string>
using namespace std;

enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };

class Person
{
protected:
   string name;
public:
   Person() {setName(""); }
   Person(string pName) { setName(pName); }
   void setName(string pName) { name = pName; }
   string getName() const { return name; }
};

class Student:public Person
{
private:
   Discipline major;
   Person *advisor;
public:
   // Constructor
   Student(string sname, Discipline d, Person *adv);

   void setMajor(Discipline d) { major = d; }
   Discipline getMajor() const { return major; }
   void setAdvisor(Person *p) { advisor = p; }
   Person *getAdvisor() const { return advisor; }
};
class Faculty:public Person
{
private:
   Discipline department;
public:
   // Constructor
   Faculty(string fname, Discipline d) : Person(fname)
   {
      department = d;
   }
   void setDepartment(Discipline d) { department = d; }
   Discipline getDepartment() const { return department; }
};
```

## Contents of inheritance2.cpp

```cpp
#include "inheritance2.h"
//********************************************************************
// Constructor for the Student class. *
//********************************************************************
Student::Student(string sname, Discipline d, Person *adv)
: Person(sname) // Base constructor initialization
{
   major = d;
   advisor = adv;
}
```

The new constructors are demonstrated in Program 11-21App on the book’s companion website, which is virtually the same as Program 11-19. The only difference is that Program 11-21App includes inheritance2.h rather than inheritance1.h, and must be compiled and linked with inheritance2.cpp. It can be found in the file Pr11-21App.cpp on the book’s companion website.

It is important to remember that the arguments to the base class constructor must be specified in the definition of the derived class constructor, and not in its declaration. In the case of the Student class, the declaration of the constructor occurs at line 25 of the inheritance2.h file. The corresponding definition starts at line 5 of the inheritance2.cpp file, and specifies the argument to pass to the Person superclass in line 6.

![](img/34e6087a6b084e502c9233c5b61bc3ee_797_0.png)

## Checkpoint

- 11.42 What is the reason that base class constructors are called before derived class constructors?
- 11.43 Why do you think the arguments to a base class constructor are specified in the definition of the derived class constructor rather than in the declaration?
- 11.44 Passing arguments to base classes constructors solves the problem of selecting a base class constructor in inheritance. Can the same problem arise with composition? That is, might there be a case where a constructor of a class might have to pass arguments to the constructor of a contained class? If so, guess the syntax that would be used to pass the parameters, and construct a simple example to verify your guess.

## 11.45 What will the following program display?

```cpp
#include <iostream>
using namespace std;
class Base
{
    public:
        Base() { cout << "Entering the base.\n"; }
        ~Base() { cout << "Leaving the base.\n"; }
};

class Camp : public Base
{
    public:
        Camp() { cout << "Entering the camp.\n"; }
        ~Camp() { cout << "Leaving the camp.\n"; }
};

int main()
{
    Camp outpost;
    return 0;
}
```

## 11.46 What will the following program display?

```cpp
#include <iostream>
#include <string>
using namespace std;

class Base
{
public:
    Base(){cout << "Entering the base.\n";}
    Base(string str)
    {
        cout << "This base is " << str << ".\n";
    }
    ~Base() {cout << "Leaving the base.\n";}
};

class Camp : public Base
{
public:
    Camp(){cout << "Entering the camp.\n";}
    Camp(string str1, string str2) : Base(str1)
    {
        cout << "The camp is " << str2 << ".\n";
    }
};

int main()
{
    Camp outpost("secure", "secluded");
    return 0;
}
```

## 11.13 Overriding Base Class Functions

CONCEPT: A derived class can override a member function of its base class by defining a derived class member function with the same name and parameter list.

It is often useful for a derived class to define its own version of a member function inherited from its base class. This may be done to specialize the member function to the needs of the derived class. When this happens, the base class member function is said to be overridden, or redefined, by the derived class.

As a simple example, suppose that we want to have a class TFaculty that will allow us to associate with each member of the faculty a title such as “Dr.”, “Professor”, or “Dean.” To accomplish this, we derive the new class from the Faculty class by adding a title data member, an appropriate constructor, a member function to set the title, and then overriding the inherited getName() member function to return a “titled” name.

```cpp
class TFaculty: public Faculty
{
private:
    string title;
public:
    // This Constructor allows the specification of a title
    TFaculty(string fname, Discipline d, string title)
        : Faculty(fname, d)
    {
        setTitle(title);
    }

    void setTitle(string title) { this->title = title; }

    // Override the getName function
    string getName() const { return title + " " + name; }
};
```

Program 11-21 illustrates the use of this class and its overridden member function. It uses the files inheritance3.h and inheritance3.cpp. The inheritance3.h file is just inheritance2.h with the class declaration of TFaculty added, and inheritance3.cpp is the same as inheritance2.cpp. Code listings of inheritance2.h and inheritance2.cpp can be found at the end of Section 11.12. Copies of all these files are included on the book’s companion website.

**Program 11-21**

```cpp
// This program illustrates member function overriding.
#include "inheritance3.h"
#include <iostream>
using namespace std;

// These arrays of string are used to output
// values of enumerated types
const string dName[] =
{ "Archeology", "Biology", "Computer Science" };

const string cName[] =
{ "Freshman", "Sophomore", "Junior", "Senior" };

int main()
{
// New constructor allows specification of title
TFaculty prof("Indiana Jones", ARCHEOLOGY, "Dr.");
Student st("Sean Bolster", ARCHEOLOGY, &prof);

// Use the new TFaculty version of getName
cout << prof.getName() << " teaches "
<< dName[prof.getDepartment()] << "." << endl;

// This call uses the Person version of getName
Person *pAdvisor = st.getAdvisor();
cout << st.getName() << "'s advisor is "
<< pAdvisor->getName() << ".";

return 0;
}
```

Program Output
Dr. Indiana Jones teaches Archeology.
Sean Bolster's advisor is Indiana Jones.

## Choosing Between Base and Derived Class Versions of an Overriding Function

An object of a derived class that has overridden a base class member function contains more than one version of the member function. The compiler will determine which of the several versions to call by using type information in the expression used to make the call to the member function. For example, in Program 11-21, there are two calls to getName():

- 1. The call prof.getName() returns Dr. Indiana Jones because the function is called through prof, which has type TFaculty. The compiler calls the TFaculty version getName().
- 2. The call pAdvisor->getName() returns Indiana Jones without the “Dr.” because the function is called through the pointer pAdvisor, which is a pointer to Person. The compiler calls the Person version of getName().

## The Difference Between Overloading and Overriding

Both overloading and overriding involve the definition of different functions with the same name. There are differences between the two concepts, however. Overriding can only be done in the context of inheritance and refers to the defining of a member function by a
