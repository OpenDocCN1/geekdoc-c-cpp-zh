
## 11.10 Inheritance

### Generalization and Specialization

In the real world you can find many objects that are specialized versions of other more general objects. For example, the term “insect” describes a very general type of creature with numerous characteristics. Because grasshoppers and bumblebees are insects, they have all the general characteristics of an insect. In addition, they have special characteristics of their own. For example, the grasshopper has its jumping ability, and the bumblebee has its stinger. Grasshoppers and bumblebees are specialized versions of an insect. This is illustrated in Figure 11-5.

### Figure 11-5

![](img/9245f44394d422ccff065269d9e9978e_784_0.png)

### Inheritance and the Is-a Relationship

When one object is a specialized version of another object, there is an is-a relationship between them. For example, a grasshopper is an insect. Here are a few other examples of the is-a relationship.

- A poodle is a dog.
- A car is a vehicle.
- A rectangle is a shape.

When an is-a relationship exists between objects, it means that the specialized object has all of the characteristics of the general object, plus additional characteristics that make it special. In object-oriented programming, inheritance is used to create an is-a relationship between classes.

Inheritance involves a base class and a derived class. The base class is the general class and the derived class is the specialized class. The derived class is based on, or derived from, the base class. You can think of the base class as the parent and the derived class as the child. This is illustrated in Figure 11-6.

![](img/9245f44394d422ccff065269d9e9978e_785_0.png)

The derived class inherits the member variables and member functions of the base class without any of them being rewritten. Furthermore, new member variables and functions may be added to the derived class to make it more specialized than the base class. To take a specific example, consider a college or university environment where there are both students and faculty personnel. Suppose that we have a class Person with a name data member and member functions for working with the name member:

```cpp
class Person{
private:
string name;
public:
Person(){ setName(""); }
Person(string pName) { setName(pName); }
void setName(string pName) { name = pName; }
string getName() const { return name;}
};
```

Assuming the enumerated types

```cpp
enum Discipline {
ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE
};
enum Classification {
FRESHMAN, SOPHOMORE, JUNIOR, SENIOR
};
```

to define the range of disciplines in which studies are offered and the classification of students, we can define both the Student and Faculty classes as classes that inherit from the Person class. This makes sense because a Student is a Person, and a Faculty member is also a Person.

To define a class by inheritance, we need to specify the base class plus the additional members that the derived class adds to the base class. Let's say that in addition to having all the characteristics of a Person, a Student must declare a major in some discipline and have an academic advisor who is a Person. The Student class can be defined as follows:

```cpp
class Student : public Person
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
```

We assume that many different students may have the same advisor. Having each Student object store a copy of the advisor data would lead to unnecessary duplication and would force us to update each student object whenever the advisor data is updated. The Student object stores a pointer to the advisor to avoid these and other problems.

The first part of the first line of the class declaration specifies Student as the name of the class being defined and specifies the existing class Person as its base class:

![](img/9245f44394d422ccff065269d9e9978e_786_0.png)

The key word public that precedes the name of the base class is the base class access specification. It affects how the members of the base class will be accessed by the member functions of the derived class, and by code outside of the two classes. We will discuss the base class access specification in greater detail in a later section.

A class can be used as the base class for more than one derived class. In particular, a Faculty class can also be derived from the Person class as follows:

```cpp
class Faculty : public Person
{
private:
    Discipline department;
public:
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment() const { return department; }
};
```

Thus a Faculty object is a Person object that has a home department. It is also important to note that each object of the derived class will contain all members of the base class. This is illustrated by Figure 11-7 in the case of the Student and Person classes.

### Figure 11-7

| Class Person | Class Student |
| :--- | :--- |
| Members: | Members inherited from Person: |
| string name | string name |
| Person() | Person() |
| Person(string) | Person(string) |
| void setName(string) | void setName(string) |
| string getName() | string getName() |
| | New Members added by Student |
| | Discipline major |
| | Person *advisor |

Program 11-18 demonstrates the creation and use of an object of a derived class by creating a Faculty object. The program uses arrays of strings that map values of enumerated types to strings to enable printing of enumerated types in the form of strings. The included “inheritance.h” file contains declarations of the Person, Student, and Faculty classes, as well as the enumerated types Discipline and Classification.

### Contents of Inheritance.h

```cpp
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
Discipline getDepartment() { return department; }
};
```

### Program 11-18

```cpp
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

### Superclasses and Subclasses

We can think of a class as describing the set of all objects that have certain characteristics. An object of a derived class inherits all the characteristics of the base class, so it can be regarded as belonging to the base class. Thus objects of the derived class are just specialized objects of the base class. For this reason, the derived class is often called a subclass of the base class, and the base class is called a superclass of the derived class.

### Multiple Inheritance

C++ supports multiple inheritance, in which a derived class simultaneously derives from two or more base classes. Although interesting, multiple inheritance can lead to programs that are very difficult to understand, and is rarely useful in practice. You can find a discussion of it in Appendix H on the book's companion website.
