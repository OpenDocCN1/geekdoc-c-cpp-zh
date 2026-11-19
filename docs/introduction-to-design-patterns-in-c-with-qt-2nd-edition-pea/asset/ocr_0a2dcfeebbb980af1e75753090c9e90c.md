Person has attributes that should be inherited only once. It makes no sense for a GradTeachingFellow to have two birthdates and two names. **virtual inheritance** eliminates the redundancy.

The strange problems that can arise when multiple inheritance is used in controversial ways, especially with the added complexities of virtual versus non-virtual inheritance/functions, seem to have prompted the designers of Java to exclude multiple inheritance from their language. Instead, Java permits the programmer to define an interface, which consists only of abstract (pure virtual) functions. A Java class can then use the `implements` clause to implement as many interfaces as it needs.

# 22.3.3.2 virtual Base Classes

A base class may be declared virtual. A virtual base class shares its representation with all other classes that have the same virtual base class.

Adding the keyword `virtual` in the `classHeads` of `Student` and `Teacher`, and leaving all the other details of the class definitions the same, produces Example 22.9.

# EXAMPLE 22.2.9 src/multinheritance/people.h

```
#include "qdatetime.h"

class Person {
public:
    Person(QString name, QDate birthdate)
        QObject(name.ascii()),
        m_Birthdate(birthdate) {}

    Person(const Person& p) : QObject(p),
        m_Birthdate(p.m_Birthdate) {}

private:
    QDate m_Birthdate;
};

class Student : virtual public Person {
}; // other class members

class Teacher : virtual public Person {
}; // other class members
```