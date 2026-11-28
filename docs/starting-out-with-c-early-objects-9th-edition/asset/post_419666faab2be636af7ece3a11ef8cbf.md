
Indicate whether each member of the CheckPoint class is private, protected, public, or inaccessible:
a
b
c
setA
setB
setC

B) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : protected CheckPoint
Indicate whether each member of the CheckPoint class is private, protected, public, or inaccessible:
a
b
c
setA
setB
setC

C) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : public CheckPoint
Indicate whether each member of the CheckPoint class is private, protected, public, or inaccessible:
a
b
c
setA
setB
setC

D) Suppose the Quiz class, derived from the CheckPoint class, is declared as
class Quiz : CheckPoint
Is the CheckPoint class a private, public, or protected base class?

## 11.14 Constructors, Destructors, and Inheritance

CONCEPT: When an object of a derived class is being instantiated, the base class constructor is called before the derived class constructor. When the object is destroyed, the derived class destructor is called before the base class destructor.

Recall that constructors are automatically called by the compiler whenever an object of a class is being created. Because every object of a derived class can be regarded as having an object of the base class embedded within it, the creation of a derived class object involves the creation of the embedded base class object. The compiler will always call the base class constructor before it calls the derived class constructor. This order is reversed upon destruction of a derived class object; the destructor in the derived class is called before the destructor in the base class. This order permits the derived class constructors and destructors to use data or member functions of the base class in doing their work.

Program 11-24 illustrates this behavior in a simple program.

### Program 11-24

```cpp
1 // This program demonstrates the order in which base and
2 // derived class constructors and destructors are called.
3 #include <iostream>
4 #include <memory>
5 using namespace std;
6
7 // Base class
8 class BaseDemo
9 {
10 public:
11 BaseDemo() // Constructor
12 {
13 cout << "This is the BaseDemo constructor.\n";
14 }
15 virtual ~BaseDemo() // Destructor
16 {
17 cout << "This is the BaseDemo destructor.\n";
18 }
19 };
20
21 // Derived class
22 class DeriDemo : public BaseDemo
23 {
24 public:
25 DeriDemo() //Constructor
26 {
27 cout << "This is the DeriDemo constructor.\n";
28 }
29 virtual ~DeriDemo() // Destructor
30 {
31 cout << "This is the DeriDemo destructor.\n";
32 }
33 };
34
35 int main()
36 {
37 cout << "We will now create a DeriDemo object.\n";
38 shared_ptr<DeriDemo> d = make_shared<DeriDemo>();
39 cout << "The program is now going to end.\n";
40 return 0;
41 }
```

### Program Output

We will now create a DeriDemo object.
This is the BaseDemo constructor.
This is the DeriDemo constructor.
The program is now going to end.
This is the DeriDemo destructor.
This is the BaseDemo destructor.

> NOTE: It is good programming practice to tag the destructors of base and derived classes with the key word virtual. We will study the concept of virtual member functions in Chapter 15.

### Passing Arguments to Base Class Constructors

As already mentioned, the compiler will automatically call a base class constructor before executing the derived class constructor. The compiler's default action is to call the default constructor in the base class. Some classes, however, may not have a default constructor. Also, the programmer may want to specify which of several base class constructors should be called during the creation of a derived class object.

In these cases, the programmer must explicitly specify which base class constructor should be called by the compiler. This is done by specifying the arguments to the selected base class constructor in the definition of the derived class constructor.

The syntax for passing arguments to base class constructors is simple: The header for the derived class constructor is followed by a colon, an indication of which base class constructor to call, and the arguments to be passed. To illustrate, we will modify the constructor for the Faculty class so that it invokes a constructor in the Person class.

The constructor in its previous form was

```cpp
Faculty(const string& fname, Discipline d)
{
    name = fname;
    department = d;
}
```

It now becomes

```cpp
Faculty(const string& fname, Discipline d) : Person(fname)
{
    department = d;
}
```

Notice that one of the arguments passed to the derived class constructor is passed to the base class constructor. In general, the argument passed to the base class constructor may be any expression and may involve any variables that are in scope at the point of the call to the derived class constructor. For example, a string literal, or even a global string variable, could have been passed as the argument to the Person constructor. If, for example, it was desired that the name of a faculty member default to that of the ubiquitous “Dr. Staff,” the following constructor would be just what we want:

```cpp
Faculty(Discipline d) : Person("Staff")
{
    department = d;
}
```

In general, the base class constructor may take any number of parameters.

### Contents of inheritance2.h

```cpp
1 #include <string>
2 #include <memory>
3 using namespace std;
enum class Discipline {ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE};
enum class Classification {FRESHMAN, SOPHOMORE, JUNIOR, SENIOR};
class Person
{
protected:
    string name;
public:
    Person() { setName(""); }
    Person(const string& pName) { setName(pName); }
    void setName(const string& pName) { name = pName; }
    string getName() const { return name; }
};
class Student:public Person
{
private:
    Discipline major;
    shared_ptr<Person> advisor;
public:
    // Constructor.
    Student(const string& sname, Discipline d,
        const shared_ptr<Person>& adv);
    void setMajor(Discipline d) { major = d; }
    Discipline getMajor() const { return major; }
    void setAdvisor(const shared_ptr<Person>& p) { advisor = p; }
    shared_ptr<Person> getAdvisor() const { return advisor; }
};
class Faculty :public Person
{
private:
    Discipline department;
public:
    // Constructor
    Faculty(const string& fname, Discipline d) : Person(fname)
    {
        department = d;
    }
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment() const { return department; }
};
```

### Contents of inheritance2.cpp

```cpp
#include "inheritance2.h"
////////////////////////////////////////////////////////////////
// Constructor for the Student class.                    *
////////////////////////////////////////////////////////////////
Student::Student(const string& sname, Discipline d,
    const shared_ptr<Person>& adv)
    : Person(sname) // Base constructor initialization
{
    major = d;
   advisor = adv;
}
```

The new constructors are demonstrated in Program 11-25App on the book's companion website, which is virtually the same as Program 11-23. The only difference is that Program 11-25App includes inheritance2.h rather than inheritance1.h, and must be compiled and linked with inheritance2.cpp. It can be found in the file Pr11-25App on the book's companion website.

It is important to remember that the arguments to the base class constructor must be specified in the definition of the derived class constructor, and not in its declaration. In the case of the Student class, the declaration of the constructor occurs at line 26 of the inheritance2.cpp file. The corresponding definition starts at line 5 of the inheritance2.cpp file and specifies the argument to pass to the Person superclass in line 7.

### Checkpoint

- 11.48 What is the reason that base class constructors are called before derived class constructors?

- 11.49 Why do you think the arguments to a base class constructor are specified in the definition of the derived class constructor rather than in the declaration?

- 11.50 Passing arguments to base classes constructors solves the problem of selecting a base class constructor in inheritance. Can the same problem arise with composition? That is, might there be a case where a constructor of a class might have to pass arguments to the constructor of a contained class? If so, guess the syntax that would be used to pass the parameters, and construct a simple example to verify your guess.

- 11.51 What will the following program display?

```cpp
#include <iostream>
#include <memory>
using namespace std;

class Base
{
public:
    Base() { cout << "Entering the base.\n"; }
    virtual ~Base() { cout << "Leaving the base.\n"; }
};
class Camp : public Base
{
public:
    Camp() { cout << "Entering the camp.\n"; }
    virtual ~Camp() { cout << "Leaving the camp.\n"; }
};
int main()
{
    shared_ptr<Camp> outpost = make_shared<Camp>();
    return 0;
}
```

- 11.52 What will the following program display?

```cpp
#include <iostream>
#include <string>
#include <memory>
```
