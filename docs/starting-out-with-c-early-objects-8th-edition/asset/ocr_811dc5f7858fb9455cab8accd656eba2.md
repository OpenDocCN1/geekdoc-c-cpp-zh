Appendix F on the book's companion website shows how to represent inheritance using UML.

# 11.11 Protected Members and Class Access

CONCEPT: Protected members of a base class are like private members, except they may be accessed by derived classes. The base class access specification determines how private, protected, and public base class members are accessed when they are inherited by the derived class.

Until now you have used two access specifications within a class: private and public. C++ provides a third access specification, protected. Protected members of a base class are like private members, except they may be accessed by member functions of a derived class. Protected members are inaccessible to all other code in the program.*

Let us suppose we want to add to the `Faculty` class a constructor that takes as parameter the name and department of a professor. The best way to accomplish this is to have the constructor call the `setName()` member function inherited from the `Person` class. To illustrate the use of protected members, however, we will change the access specification of the `name` field of the `Person` class to `protected` and have the `Faculty` constructor access it directly. We make similar changes to the `Student` class, adding a constructor that takes parameters and sets the protected member name. The resulting code is stored in the `inheritance1.h` file:

```
Contents of Inheritance1.h
1 #include <string>
2 using namespace std;
3
4 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
5 enum Classification { Freshman, Sophomore, Junior, Senior };
6
7 class Person
8 {
9 protected:
10 string name;
11 public:
12 Person() { setName("");}
13 Person(string pName) { setName(pName);}
14 void setName(string pName) { name = pName; }
15 string getName() const { return name; }
16 };
17
18 class Student:public Person
19 {
20 private:
21 Discipline major;
22 Person *advisor;
```

* Friend functions and friend classes have access to both private and protected members.