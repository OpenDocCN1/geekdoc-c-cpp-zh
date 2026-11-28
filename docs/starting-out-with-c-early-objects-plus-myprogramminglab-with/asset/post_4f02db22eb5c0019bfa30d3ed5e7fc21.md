
```
17
18 class Student:public Person
19 {
20 private:
21 Discipline major;
22 Person *advisor;
23 public:
24 Student(string sname, Discipline d, Person *adv)
25 : Person(sname)
26 {
27 major = d;
28 advisor = adv;
29 }
30 void setMajor(Discipline d) { major = d; }
31 Discipline getMajor() const { return major; }
32 void setAdvisor(Person *p) { advisor = p; }
33 Person *getAdvisor() const { return advisor; }
34 };
35
36 class Faculty:public Person
37 {
38 private:
39 Discipline department;
40 public:
41 Faculty(string fname, Discipline d) : Person(fname)
42 {
43 department = d;
44 }
45 void setDepartment(Discipline d) { department = d; }
46 Discipline getDepartment() const { return department; }
47 };


49


50 class TFaculty : public Faculty
51 {
52 private:
53 string title;
54 public:
55 TFaculty(string fname, Discipline d, string title)
56 : Faculty(fname, d)
57 {
58 setTitle(title);
59 }
60 void setTitle(string title) { this->title = title; }

61
62 // Override getName()
63 string getName() const
64 {
65 return title + " " + Person::getName();
66 }
67 };
```

Here are other examples of assigning derived class pointers to base classes:

```
Person *ptp;
TFaculty *ptf;
// Pointer to Derived class is assigned to Base class
// pointer
ptp = new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr. ");
// Assigning a base class pointer to a derived class
// pointer requires a typecast
ptf = static_cast<TFaculty *>(ptp);
```

In this section of code, the new operator returns a pointer to the derived class TFaculty,
which is assigned to the base class pointer ptp. The base class pointer ptp is then assigned
to ptf using a type cast.

These compatibility rules apply in two other cases. A function that is declared as
taking a pointer to a base class will accept a pointer to a derived class object as an actual
parameter. Also, a function that declares a return type of a pointer to a particular class C
may actually return a pointer on object of a class derived from C.

## Using Type Casts with Base Class Pointers

We have seen that a pointer to a particular class C may actually be pointing an object of a
class derived from C. In this case, the class type of the pointer will be different from the
class type of the object, and C++ defaults to using the class of the pointer to determine
access to the members of the object. As an example, consider the statement

```
Person *pPerson = new Faculty("Donald Knuth", COMPUTER_SCIENCE);
```

Even though this assignment is legal, it does not make the pointer pPerson aware of
additional members of the Faculty class that are not in the Person class. Consequently,
an attempt to access members of the Faculty class through pPerson, such as

```
pPerson->setDepartment(BIOLOGY); // compiler error!
```

is rejected by the compiler. If we do know that pPerson actually points to a Faculty
object, we can use a type cast to get the compiler to accept the statement:

```
static_cast<Faculty *>(pPerson)->setDepartment(BIOLOGY);
```

The type cast informs the compiler that pPerson is actually pointing to a Faculty object
derived from the Person base class. Alternatively, we can first cast pPerson to a pointer to
Faculty, and then use the new pointer:

```
Faculty *pFaculty = static_cast<Faculty *>(pPerson);
pFaculty->setDepartment(BIOLOGY);
```

In general, a pointer to a base class that actually points to a derived class object must first
be appropriately cast before the additional features of the derived class can be used.

Recall from Chapter 11 that a derived class may override member functions that are
defined in its base class. When a pointer to a base class is being used to access a member
function that has been overridden by the derived class, the default C++ behavior is to use
the version of the function that is defined in the class of the pointer rather than in the class
of the object. For example, the code

```
Person *pP = new TFaculty("Indiana Jones", ARCHEOLOGY);
```

sets pf, which is a pointer to the base class Person, to point to a TFaculty object. Note that TFaculty overrides the getName function defined in Person. In executing the statement

```
cout << pf->getName();
```

the compiler is not aware that the actual class type of the object is TFaculty. The compiler sees the class type of the pointer and assumes that the class type of the object is the same as that of the pointer. Therefore, it calls the version of getName defined in the Person class. Program 15-1 illustrates these concepts.

## Program 15-1

```
1 // This program demonstrates type compatibility within
2 // an inheritance hierarchy.
3 #include "inheritance4.h"
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 Person *pp;
10 Faculty *pf;
11 TFaculty *ptf;
12 ptf = new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr.");
13
14 // Calling getName through a pointer to TFaculty uses
15 // the version of getName in TFaculty
16 cout << "Get name through a pointer to TFaculty: ";
17 cout << ptf->getName() << endl;
18
19 // Assignment of derived to base needs no cast
20 pf = ptf;
21
22 // Calling getName through a pointer to Faculty uses the
23 // version of getName in Faculty
24 cout << "Get name through a pointer to Faculty: ";
25 cout << pf->getName() << endl;
26
27 // Assignment of derived to base needs no cast
28 pp = pf;
29
30 // Derived class members can be accessed using a cast
31 cout << "Get name through a cast to pointer to TFaculty: ";
32 cout << static_cast<TFaculty *>(pp)->getName() << endl;
33
34 // Assignment from base to derived needs a cast
35 TFaculty *ptf1;
36 ptf1 = static_cast<TFaculty *>(pp);
37
38 // Access getName through a pointer to TFaculty
39 cout << "Get name through a pointer to TFaculty: ";
40 cout << ptf1->getName();
41
42 return 0;
43 }
```

## Program 15-1 (continued)

```
Program Output
Get name through a pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to Faculty: Indiana Jones
Get name through a cast to pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to TFaculty: Dr. Indiana Jones
```

## 15.2 Polymorphism and Virtual Member Functions

CONCEPT: Virtual functions allow the most specific version of a member function in an inheritance hierarchy to be selected for execution. Virtual functions make polymorphism possible.

![](img/9245f44394d422ccff065269d9e9978e_965_0.png)

A piece of code is said to be *polymorphic* if executing the code with different types of data produces different behavior. For example, a function would be called polymorphic if it executes differently when it is passed different types of parameters.

To illustrate polymorphism, consider the following program. The program creates an array of (pointers to) Person objects of type Student, Faculty, and TFaculty. It then prints the names in all the objects using the same code. Because an array can only hold elements of one type, we must use an array of pointers to the base class.

## Program 15-2

```
1 // This exhibits the default non-polymorphic behavior of C++.
2 #include "inheritance4.h"
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 // Create an array of pointers to Person objects
9 const int NUM_PEOPLE = 5;
10 Person *arr[NUM_PEOPLE] =
11 {
12 new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr."),
13 new Student("Thomas Cruise", COMPUTER_SCIENCE, NULL),
14 new Faculty("James Stock", BIOLOGY),
15 new TFaculty("Sharon Rock", BIOLOGY, "Professor"),
16 new TFaculty("Nicole Eweman", ARCHEOLOGY, "Dr.")
17 };
18 // Print the names of the Person objects
19 for (int k = 0; k < NUM_PEOPLE; k++)
20 {
21 cout << arr[k]->getName() << endl;
22 }
23 return 0;
24 }
```

## Program 15-2 (continued)

### Program Output

Indiana Jones
Thomas Cruise
James Stock
Sharon Rock
Nicole Eweman

Notice that the program calls the Person version of the getName function for all objects in the array, even though the TFaculty objects have their own, more specialized version. This code is obviously not polymorphic, for it executes the same member function for each object, regardless of its type. In other words, it does not behave differently for different types of objects.

To better understand what is happening, we need to take a closer look at each of the five calls

```
arr[k]->getName()
```

used to retrieve the name to be printed. In each of these calls, a pointer arr[k] to the base class Person is used to invoke the getName function in objects of different derived classes. Some of these classes, like TFaculty, override getName to provide a more specialized version of that function. When arr[k] is pointing to a TFaculty object, the compiler must choose between the getName defined in Person, the class of the pointer, and the getName defined in TFaculty, the class that the object actually belongs to. The default C++ behavior is to use the class type of the pointer rather than that of the object to determine which version of an overridden function to call.

The scenario of invoking a member function of a derived class object through a base class pointer is a common occurrence in object-oriented programming. Let us say that we have a base class B with a member function mfun() and a base class pointer ptr that is pointing to an object of a derived class D.

```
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
Base *ptr = new D();
