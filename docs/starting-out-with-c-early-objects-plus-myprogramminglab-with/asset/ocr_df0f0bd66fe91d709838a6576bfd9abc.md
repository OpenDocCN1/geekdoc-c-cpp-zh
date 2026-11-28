Program 11-18 demonstrates the creation and use of an object of a derived class by creating a Faculty object. The program uses arrays of strings that map values of enumerated types to strings to enable printing of enumerated types in the form of strings. The included “inheritance.h” file contains declarations of the Person, Student, and Faculty classes, as well as the enumerated types Discipline and Classification.

# Contents of Inheritance.h

```
1 #include <string>
2
3 using namespace std;
4
5 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
6 enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
7
8 class Person
9 {
10 private:
11 string name;
12 public:
13 Person() { setName(""); }
14 Person(string pName) { setName(pName); }
15 void setName(string pName) { name = pName; }
16 string getName() const { return name; }
17 };
18
19 class Student:public Person
20 {
21 private:
22 Discipline major;
23 Person *advisor;
24 public:
25 void setMajor(Discipline d) { major = d; }
26 Discipline getMajor() const { return major; }
27 void setAdvisor(Person *p) { advisor = p; }
28 Person *getAdvisor() const { return advisor; }
29 };
30
31 class Faculty:public Person
32 {
33 private:
34 Discipline department;
35 public:
36 void setDepartment(Discipline d) { department = d; }
37 Discipline getDepartment() { return department; }
38 };
```

# Program 11-18

```
1 // This program demonstrates the creation and use
2 // of objects of derived classes.
3
4 #include <iostream>
5 #include "inheritance.h"
6 using namespace std;
```