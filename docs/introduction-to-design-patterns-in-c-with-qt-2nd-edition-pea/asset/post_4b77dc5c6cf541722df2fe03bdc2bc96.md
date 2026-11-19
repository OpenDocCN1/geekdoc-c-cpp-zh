
## FIGURE 22.4 Person–Student–Teacher

Here, the class GradTeachingFellow is derived from two classes: Student and Teacher.

```cpp
class GradTeachingFellow : public Student,
                               public Teacher {
// class member functions and data members
};
```

Name conflicts and design problems can arise from the improper use of multiple inheritance. In this example, the getDepartment() function exists in both Student and Teacher. The student could be studying in one department and teaching in another, for example.

## QUESTION

What happens when you call getDepartment() on a GraduateTeachingFellow?

```cpp
GraduateTeachingFellow gtf;
Person* pptr = gtf;
Student* sptr = &gtf;
Teacher* tptr = &gtf;
gtf.Teacher::getDepartment();
gtf.Student::getDepartment();
sptr->getDepartment();
tptr->getDepartment();
pptr->getDepartment(); // Ambiguous: runtime error if virtual
gtf.getDepartment(); // Compiler error: ambiguous function call
```

The problem, of course, is that we have provided no getDepartment() function in the GraduateTeachingFellow class. When the compiler looks for a getDepartment() function, Student and Teacher have equal priority.

Inheritance conflicts like these should be avoided because they lead to great design confusion later. However, in this case they can also be resolved with the aid of scope resolution.

## 22.3.3.1 virtual Inheritance

In Figure 22.4, GraduateTeachingFellow inherited more than once from the same base class. There is another problem with that model: redundancy. Instances of this multiply inherited class might look like Figure 22.5.

![](img/12fdd2321a174fc4308428425c32fe0d_677_0.png)

## FIGURE 22.5 GradTeachingFellow—Nonvirtual

Person has attributes that should be inherited only once. It makes no sense for a GradTeachingFellow to have two birthdates and two names. **virtual inheritance** eliminates the redundancy.

The strange problems that can arise when multiple inheritance is used in controversial ways, especially with the added complexities of virtual versus non-virtual inheritance/functions, seem to have prompted the designers of Java to exclude multiple inheritance from their language. Instead, Java permits the programmer to define an interface, which consists only of abstract (pure virtual) functions. A Java class can then use the `implements` clause to implement as many interfaces as it needs.

## 22.3.3.2 virtual Base Classes

A base class may be declared virtual. A virtual base class shares its representation with all other classes that have the same virtual base class.

Adding the keyword `virtual` in the `class heads` of `Student` and `Teacher`, and leaving all the other details of the class definitions the same, produces Example 22.9.

## EXAMPLE 22.9 src/multinheritance/people.h

```cpp
#include "qdatetime.h"

class Person {
public:
    Person(QString name, QDate birthdate)
        : QObject(name.ascii()),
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

```cpp
class GraduateTeachingFellow : public Student, public Teacher
{
public:
    GraduateTeachingFellow(const Person& p,
                           const Student& s, const Teacher& t) :
        Person(p), Student(s), Teacher(t) {}
};
```

- 1 Note keyword virtual here.
- 2 virtual inheritance.
- 3 virtual not needed here.
- 4 It is necessary to initialize all virtual base classes explicitly in multiply-derived classes, to resolve ambiguity about how they should be initialized.

After using virtual inheritance, an instance of GradTeachingFellow might look like Figure 22.6.

![](img/12fdd2321a174fc4308428425c32fe0d_679_0.png)

## FIGURE 22.6 GradTeachingFellow--virtual

Each instance of a class that virtually inherits from another has a pointer (or a variable offset) to its virtual base class subobject. The virtual base class pointer is invisible to the programmer, and in general, not necessary to change.

With multiple inheritance, each virtual base class pointer points to the same object, effectively enabling the base class object to be shared among all of the derived-class "parts."

For any class with a virtual base among its base classes, a member initialization entry for that virtual base must appear in the member initialization for that class. Otherwise, the virtual base gets default initialization.

## 22.4 public, protected, and private Derivation

Most of the time, you are likely to see classes using public derivation; for example

```cpp
class Square : public Shape {
// ... };
```

public derivation describes an interface relationship between two classes. This means that the interface (public part) of the base class merges with the interface of the derived class. When it is correct to say that a derived object is a base class object, public derivation is appropriate. For example, a square is a shape (with certain additional attributes).

Much less commonly you might see protected or private derivation. This is considered an implementation relationship, rather than an is a relationship. The base class interface (public part) gets merged with the implementation (private or protected, depending on the kind of derivation) of the derived class.

In effect, private derivation is like adding an extra object as a private data member to the derived class.

Similarly, protected derivation is like adding an object as a protected data member to the derived class, but it shares the this pointer.

Example 22.10 is a concrete example of a situation in which private derivation might be appropriate. The template class Stack is privately derived from QList. The rationale for doing this is that a stack is, by definition, a data structure that limits access to the top item. The class qStack, which is publicly derived from QVector, has the expected public interface for a stack, but it also gives client code unlimited access to the items in the stack because it contains the entire public interface of QVector. Our Stack class is privately derived from QList, so its public interface limits client code access to the handful of stack operations that are consistent with the definition of that data structure.

## EXAMPLE 22.10 src/privatederiv/stack.h

```cpp
#ifndef _STACK_H_
#define _STACK_H_

#include <QList>

template<class T>
class Stack : private QList<T> {
public:
    bool isEmpty() const {
        return QList<T>::isEmpty();
    }
    T pop() {
        return takeFirst();
    }
    void push(const T& value) {
        prepend(value);
    }
    const T& top() const {
        return first();
    }
    int size() const {
        return QList<T>::size();
    }
    void clear() {
        QList<T>::clear();
    }
};
#endif
```

Example 22.11 shows that an attempt by client code to use the Stack's base class (QList) interface is not allowed.

## EXAMPLE 22.11 src/protected/deriv/test-cpp

```cpp
#include "stack.h"
#include <QString>
#include <iostream>
using namespace std;

int main() {
    Stack<QString> strs;
    strs.push("nic");
    strs.push("hae");
    strs.push("hoc");
    // strs.removeAt(2);

    int n = strs.size();
    cout << n << " items in stack" << endl;
    for (int i = 0; i < n; ++i)
        cout << strs.pop() << endl;
}
```

- 1 Error: inherited QList methods are private.

So, `private` derivation provides a way to hide the `public` interface of a base class, when the base class is needed only for implementation purposes. What about `protected` derivation?

Suppose you want to derive `XStack`, a particular kind of stack, from this `Stack` class. With `Stack` privately derived from `QList`, you will not be able to use any `QList` member functions in the implementation of `XStack`. If you need to use some of the `QList` functions when you implement `XStack`, then you must use protected derivation when you derive `Stack` from `QList`. `protected` derivation makes the `public` interface of `QList` `protected` in `Stack`. Internally, this enables classes derived from `Stack` to use the inherited `QList` `protected` interface.

## 22.5 Review Questions

- 1. What is a vtable?
- 2. What is a polymorphic type?
- 3. Which kinds of member functions are not inherited? Why?
- 4. Under what circumstances should you have `virtual` destructors?
- 5. What happens when a `virtual` function is called from a base class constructor?
- 6. What is `virtual` inheritance? What problems can it be used to solve?
- 7. Why would you use nonpublic derivation?
