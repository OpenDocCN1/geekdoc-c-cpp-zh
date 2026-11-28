
### Program 15-1 (continued)

```cpp
// Assignment from base to derived needs a cast
shared_ptr<TFaculty> ptf1;
ptf1 = static_pointer_cast<TFaculty>(pp);

// Access getName through a pointer to TFaculty
cout << "Get name through a pointer to TFaculty: ";
cout << ptf1->getName();

cout << endl;
return 0;
}
```

### Program Output

Get name through a pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to Faculty: Indiana Jones
Get name through a cast to pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to TFaculty: Dr. Indiana Jones

## 15.2 Polymorphism and Virtual Member Functions

CONCEPT: Virtual functions allow the most specific version of a member function in an inheritance hierarchy to be selected for execution. Virtual functions make polymorphism possible.

A piece of code is said to be polymorphic if executing the code with different types of data produces different behavior. For example, a function would be called polymorphic if it executes differently when it is passed different types of parameters.

To illustrate polymorphism, consider the following program, Program 15-2. The program creates a vector of (pointers to) Person objects of type Student, Faculty, and TFaculty. It then prints the names in all the objects using the same code. Because a vector can only hold elements of one type, we must use a vector of pointers to the base class.

### Program 15-2

```cpp
// This exhibits the default non-polymorphic behavior of C++.
#include "inheritance4.h"
#include <vector>
#include <iostream>
using namespace std;

int main()
{
```

### Program 15-2 (continued)

```cpp
// Create a vector of pointers to Person objects
vector<shared_ptr<Person>> people
{
    make_shared<TFaculty>
    ("Indiana Jones", Discipline::ARCHEOLOGY, "Dr."),
    make_shared<Student>
    ("Thomas Cruise", Discipline::COMPUTER_SCIENCE, nullptr),
    make_shared<Faculty>
    ("James Stock", Discipline::BIOLOGY),
    make_shared<TFaculty>
    ("Sharon Rock", Discipline::BIOLOGY, "Professor"),
    make_shared<TFaculty>
    ("Nicole Eweman", Discipline::ARCHEOLOGY, "Dr.")
};
// Print the names of the Person objects
for (int k = 0; k < people.size(); k++)
{
    cout << people[k]->getName() << endl;
}
return 0;
}
```

### Program Output

Indiana Jones
Thomas Cruise
James Stock
Sharon Rock
Nicole Eweman

Notice that the program calls the Person version of the getName function for all objects in the array, even though the TFaculty objects have their own, more specialized version. This code is obviously not polymorphic, for it executes the same member function for each object, regardless of its type. In other words, it does not behave differently for different types of objects.

To better understand what is happening, we need to take a closer look at each of the five calls

```
people[k]->getName()
```

used to retrieve the name to be printed. In each of these calls, a pointer people[k] to the base class Person is used to invoke the getName function in objects of different derived classes. Some of these classes, like TFaculty, override getName to provide a more specialized version of that function. When people[k] is pointing to a TFaculty object, the compiler must choose between the getName defined in Person, the class of the pointer, and the getName defined in TFaculty, the class that the object actually belongs to. The default C++ behavior is to use the class type of the pointer rather than that of the object to determine which version of an overridden function to call.

The scenario of invoking a member function of a derived class object through a base class pointer is a common occurrence in object-oriented programming. Let us say that we have a base class B with a member function mfun() and a base class pointer ptr that is pointing to an object of a derived class D.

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
shared_ptr<B> ptr = make_shared<D>();
```

We want to tell the compiler that whenever we write

```
ptr->mfun()
```

the compiler should select the more specialized version of mfun() in the derived class. We can do this in C++ by declaring mfun() to be a virtual function in the base class. Virtual functions are used in C++ to support polymorphic behavior. Thus, to achieve polymorphic behavior for mfun() in the class B and all of its derived classes, we must modify the definition of B as follows:

```cpp
class B
{
public:
    virtual void mfun()
    {
        cout << "Base class version";
    }
};
```

The virtual characteristic is inherited: That is, if a member function of a derived class overrides a virtual function in the base class, then that member function is automatically virtual itself. Thus, the declaration of mfun as virtual in B makes mfun virtual in D and in all classes derived from D.

Although it is not necessary, many programmers tag all virtual functions with the key word virtual to make it easier to identify them. This is good practice, and accordingly, the definition of D should be written as follows:

```cpp
class D : public B
{
public:
    virtual void mfun()
    {
        cout << "Derived class version";
    }
};
```

In this example, the virtual function has been defined inside the class declaration. If a virtual member function is defined outside of the class declaration, the virtual key word goes on its declaration inside the class but not on the definition.

The following program, Program 15-3, is a modification of Program 15-2. In it, the getName function of the Person class has been declared virtual. It includes the inheritance5.h file, which is just the inheritance4.h file modified to make the getName function in the Person class virtual.

### Program 15-3

```cpp
Contents of Inheritance5.h
1 #include <string>
2 #include <memory>
3 using namespace std;
4
5 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
6 enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
7
8 // The Person class is modified to make getName
9 // a virtual function
10 class Person {
11 protected:
12 string name;
13 public:
14 Person() { setName(""); }
15 Person(const string& pName) { setName(pName); }
16 void setName(const string& pName) { name = pName; }
17
18 // Virtual function
19 virtual string getName() const { return name; }
20 };
21
22 class Student : public Person
23 {
24 private:
25 Discipline major;
26 shared_ptr<Person> advisor;
27 public:
28 Student(const string& sname, Discipline d,
29 const shared_ptr<Person>& adv) : Person(sname)
30 {
31 major = d;
32 advisor = adv;
33 }
34 void setMajor(Discipline d) { major = d; }
35 Discipline getMajor() const { return major; }
36 void setAdvisor(const shared_ptr<Person>& p) { advisor = p; }
37 shared_ptr<Person> getAdvisor() const { return advisor; }
38 };
39
40 class Faculty : public Person
41 {
```

### Program 15-3 (continued)

```cpp
42 private:
43 Discipline department;
44 public:
45 Faculty(const string& fname, Discipline d) : Person(fname)
46 {
47 department = d;
48 }
49 void setDepartment(Discipline d) { department = d; }
50 Discipline getDepartment() const { return department; }
51 };
52
53 class TFaculty : public Faculty
54 {
55 private:
56 string title;
57 public:
58 TFaculty(const string& fname, Discipline d, const string& title)
59 : Faculty(fname, d)
60 {
61 setTitle(title);
62 }
63
64 void setTitle(const string& title) { this->title = title; }
65
66 // Virtual function
67 virtual string getName() const override
68 {
69 return title + " " + Person::getName();
70 }
71 };
```

### Contents of Main Program, pr15-03.cpp

```cpp
1 // This program demonstrates the polymorphic behavior of C++.
2 #include "inheritance5.h"
3 #include <vector>
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 // Create a vector of pointers to Person objects
10 vector<shared_ptr<Person>> people
11 {
12 make_shared<TFaculty>
13 ("Indiana Jones", Discipline::ARCHEOLOGY, "Dr."),
14 make_shared<Student>
15 ("Thomas Cruise", Discipline::COMPUTER_SCIENCE, nullptr),
16 make_shared<Faculty>
17 ("James Stock", Discipline::BIOLOGY),
18 make_shared<TFaculty>
19 ("Sharon Rock", Discipline::BIOLOGY, "Professor"),
20 make_shared<TFaculty>
21 ("Nicole Eweman", Discipline::ARCHEOLOGY, "Dr.")
22 };
```
