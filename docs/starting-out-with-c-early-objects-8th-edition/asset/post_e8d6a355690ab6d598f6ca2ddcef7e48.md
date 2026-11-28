
```
public:
    void setMajor(Discipline d) { major = d; }
    Discipline getMajor() const { return major; }
    void setAdvisor(Person *p) { advisor = p; }
    Person *getAdvisor() const { return advisor; }
};
```

We assume that many different students may have the same advisor. Having each Student object store a copy of the advisor data would lead to unnecessary duplication and would force us to update each student object whenever the advisor data is updated. The Student object stores a pointer to the advisor to avoid these and other problems.

The first part of the first line of the class declaration specifies Student as the name of the class being defined and specifies the existing class Person as its base class:

```
class Student : public Person
```

The key word public that precedes the name of the base class is the base class access specification. It affects how the members of the base class will be accessed by the member functions of the derived class, and by code outside of the two classes. We will discuss the base class access specification in greater detail in a later section.

A class can be used as the base class for more than one derived class. In particular, a Faculty class can also be derived from the Person class as follows:

```
class Faculty : public Person
{
private:
    Discipline department;
public:
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment( ) const { return department; }
};
```

Thus a Faculty object is a Person object that has a home department in some discipline. It is also important to note that each object of the derived class will contain all members of the base class. This is illustrated by Figure 11-7 in the case of the Student and Person classes.

## Figure 11-7

| Class Person | Class Student |
| :--- | :--- |
| Members: | Members inherited from Person: |
| `string name` | `string name` |
| `Person()` | `Person()` |
| `Person(string)` | `Person(string)` |
| `void setName(string)` | `void setName(string)` |
| `string getName()` | `string getName()` |
| | New Members added by Student: |
| | `Discipline major` |
| | `Person *advisor` |

Program 11-18 demonstrates the creation and use of an object of a derived class by creating a Faculty object. The program uses arrays of strings that map values of enumerated types to strings to enable printing of values of enumerated types in the form of strings. The included “inheritance.h” file contains declarations of the Person, Student, and Faculty classes, as well as the enumerated types Discipline and Classification.

## Contents of Inheritance.h

```
#include <string>
using namespace std;

enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };

class Person
{
private:
    string name;
public:
    Person() { setName(""); }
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
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment( ) { return department; }
};
```

## Program 11-18

```
// This program demonstrates the creation and use
// of objects of derived classes.
#include <iostream>
#include "inheritance.h"

using namespace std;

// These arrays of string are used to print the
// enumerated types.
const string dName[] = {
    "Archeology", "Biology", "Computer Science"
};

const string cName[] = {
    "Freshman", "Sophomore", "Junior", "Senior"
};

int main()
{
    // Create a Faculty object
    Faculty prof;

    // Use a Person member function
    prof.setName("Indiana Jones");

    // Use a Faculty member function
    prof.setDepartment(ARCHEOLOGY);
    cout << "Professor " << prof.getName()
    << " teaches in the " << "Department of ";

    // Get department as an enumerated type
    Discipline dept = prof.getDepartment();

    // Print out the department in string form
    cout << dName[dept] << endl;

    return 0;
}
```

### Program Output

Professor Indiana Jones teaches in the Department of Archeology

## Superclasses and Subclasses

We can think of a class as describing the set of all objects that have certain characteristics. An object of a derived class inherits all the characteristics of the base class, so it can be regarded as belonging to the base class. Thus objects of the derived class are just specialized objects of the base class. For this reason, the derived class is often called a *subclass* of the base class, and the base class is called a *superclass* of the derived class.

## Multiple Inheritance

C++ supports *multiple inheritance*, in which a derived class simultaneously derives from two or more base classes. Although interesting, multiple inheritance can lead to programs that are very difficult to understand, and is rarely useful in practice. You can find a discussion of it in Appendix H on the book's companion website.

Appendix F on the book's companion website shows how to represent inheritance using UML.

## 11.11 Protected Members and Class Access

CONCEPT: Protected members of a base class are like private members, except they may be accessed by derived classes. The base class access specification determines how private, protected, and public base class members are accessed when they are inherited by the derived class.

Until now you have used two access specifications within a class: private and public. C++ provides a third access specification, protected. Protected members of a base class are like private members, except they may be accessed by member functions of a derived class. Protected members are inaccessible to all other code in the program.*

* Friend functions and friend classes have access to both private and protected members.

Let us suppose we want to add to the `Faculty` class a constructor that takes as parameter the name and department of a professor. The best way to accomplish this is to have the constructor call the `setName()` member function inherited from the `Person` class. To illustrate the use of protected members, however, we will change the access specification of the `name` field of the `Person` class to `protected` and have the `Faculty` constructor access it directly. We make similar changes to the `Student` class, adding a constructor that takes parameters and sets the protected member name. The resulting code is stored in the `inheritance1.h` file:

## Contents of Inheritance1.h

```
#include <string>
using namespace std;

enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
enum Classification { Freshman, Sophomore, Junior, Senior };

class Person
{
protected:
    string name;
public:
    Person() { setName("");}
    Person(string pName) { setName(pName);}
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
    Discipline getMajor() const {return major; }
    void setAdvisor(Person *p){advisor = p;}
    Person *getAdvisor() const { return advisor; }
};

class Faculty:public Person
{
private:
    Discipline department;
public:
    // Constructor
    Faculty(string fname, Discipline d)
    {
    // Access the protected base class member
    name = fname;
    department = d;
    }
    // Other member functions
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment( ) const { return department; }
};
```

## Contents of Inheritance1.cpp

```
#include "inheritance1.h"
//******************************************************************
// Constructor for the Student class. *
//******************************************************************
Student::Student(string sname, Discipline d, Person *adv)
{
    // Access the protected member name
    name = sname;

    // Access the other members
    major = d;
    advisor = adv;
}
```

Program 11-19 demonstrates the use of these classes.

## Program 11-19

```
//This program demonstrates the use of
//objects of derived classes.
#include "inheritance1.h"
#include <iostream>
using namespace std;

// These arrays of string are used to print
// values of enumerated types
```
