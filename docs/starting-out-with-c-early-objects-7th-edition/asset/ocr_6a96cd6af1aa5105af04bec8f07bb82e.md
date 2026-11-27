call the section() member function inherited from the person class. To illustrate the use of protected members, however, we will change the access specification of the name field of the Person class to protected and have the Faculty constructor access it directly. We make similar changes to the Student class, adding a constructor that takes parameters and sets the protected member name. The resulting code is stored in the Inheritance.h file.

```
Contents of Inheritance.h
#ifndef INHERITANCE_H
#define INHERITANCE_H
enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
enum Classification { Freshman, Sophomore, Junior, Senior };
class Person
{
protected:
    string name;
public:
    Person() { netName(""); }
    Person(string pname) { netName(pname); }
    void setName(string pname) { name = pname; }
    string getName() { return name; }
};
class Student: public Person
{
private:
    Discipline major;
    Classification advisor;
public:
    // Constructor.
    Student(string sname, Discipline d, Person* adv)
```