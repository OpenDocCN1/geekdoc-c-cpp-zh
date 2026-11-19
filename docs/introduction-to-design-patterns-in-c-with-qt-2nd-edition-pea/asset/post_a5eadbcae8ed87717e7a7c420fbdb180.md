
## 21.9 Arrays and Memory: Important Points

Following is a list of the most important points that we have raised in this chapter:

- An array is a sequence of contiguous memory cells, all of the same size.
- The array name is an alias for a const-typed pointer to the first cell of the array.
- There is no automatic default initialization of pointer variables.
- Array indices are relative offsets from the base address.
- Array subscripts are valid only when used to access members of an array and only within the declared limits of the array.
- The standard does not guarantee that the compiler can catch attempts to use the subscript operator with a pointer that is not an array.
- Arrays are passed to and returned from functions as pointers.
- It is possible to apply the arithmetic operators +, -, ++, and -- to an array pointer, subject to sensible limitations.
- The results of pointer arithmetic are undefined outside the context of an array.
- The standard does not guarantee that the compiler can catch attempts to misuse pointer arithmetic.
- Pointers can acquire values only in the following ways:
  - By initialization when they are created.
  - By assignment after they exist.
  - As a result of pointer arithmetic.
- A dynamic array of size elements of ArrayType is allocated using the syntax

```
uint size;
ArrayType * pt;
pt = new ArrayType[size];
```

- Each element of the dynamic array is given default initialization when the array is allocated.
- To deallocate such a dynamic array, it is necessary to use the syntax

```
delete[] pt;
```

## 21.10 Exercises: Memory Access

Predict the output of Example 21.8. Then build and run it. Explain the output. If it differs from your prediction, explain the difference(s).

```
EXAMPLE 21.8 src/arrays/arrayVSptr.cpp
#include <iostream>
using namespace std;

int main() {
    int a[] = { 12, 34, 56, 78};
    cout << a << " " << *a << " " << &a[1] - a << endl;
    int x = 99;

    // int &x;
    int* pa;
    cout << *pa << endl;
    pa = &x;
    cout << *pa << "\t" << *pa - &a[3] << endl;
    cout << &a[4] << "\t" << *a << &a[5] << endl;
    cout << *(a + 2) << "\t" << sizeof(int) << endl;
    void* pv = a;
    cout << *pv << endl;
    int* pi = static_cast<int*>(pv);
    cout << *(pi + 2) << endl;
    return 0;
}
```

## 21.11 Review Questions

- 1. What is defined in the following statement?
  int* p, q;

- 2. What is a memory leak? How does it happen?

- 3. Compare the way that +, -, ++, and -- operators work on pointers with the way that they work on int or double.

- 4. What happens if delete is applied to a pointer that has just been deleted?

- 5. When an array is passed to a function as a parameter, what is copied onto the stack?

- 6. What is dynamic memory? How do you obtain it in C++?

## Inheritance in Detail

This chapter formalizes and details some of the concepts introduced earlier in Chapter 6, “Inheritance and Polymorphism.” We explain how constructors, destructors, and copy assignment operators are generated and used by derived classes. We discuss how the keywords public, private, and protected can be used for base classes and members. We also provide examples of multiple inheritance.

### 22.1 virtual Pointers, virtual Tables

Each class that contains methods (virtual functions) has a virtual jump table, or vtable, which is generated as part of the “lightweight” C++ execution environment. The vtable can be implemented in a number of ways, but the simplest implementation (which is often the fastest and most lightweight) contains a list of pointers to all methods of that class. Depending on the optimization policies, it may contain additional information to aid in debugging. The compiler substitutes function names with indirect (relative to the vtable list) references to method calls.

With this in mind, we define polymorphic type explicitly as a class that contains one or more methods, and thus, requires the use of a vtable. Each instance of a polymorphic type has a `typeid`, which can be quite naturally implemented as the address of the vtable for the class.

#### vtable instead of switch

To implement indirect method-calling through vtables, the compiler generates a jump table, which is similar to a switch statement, for each polymorphic class. Programmers can often exploit vtables instead of writing their own switch statements or large compound conditionals. This is implicit in a number of design patterns, such as the Command, Visitor, Interpreter, and Strategy patterns.

A vtable cannot be built for a class unless the method definitions for all overrides are fully defined and findable by the linker.

The `typeid` of an object is set *after* the object's constructor has executed. If there are base classes, the `typeid` for an object may be set multiple times, after each base class initialization.

We use the classes defined in Example 22.1 to demonstrate that calling a `virtual` function from a constructor or destructor can have unexpected consequences.

### EXAMPLE 22.1 src/derivation/typeid/vtable.h

```
[ . . . ]
class Base {
protected:
    int m_X, m_Y;
public:
    Base();
    virtual ~Base();
    virtual void virtualFun() const;
};

class Derived : public Base {
    int m_Z;
public:
    Derived();
    ~Derived();
    void virtualFun() const ;
};

[ . . . ]
```

Example 22.2 shows what happens when a virtual function is called from a base class constructor or destructor.

### EXAMPLE 22.2 src/derivation/typeid/vtable.cpp

```
#include <QDebug>
#include <QString>
#include "vtable.h"

Base::Base() {
    m_X = 4;
    m_Y = 12;
    qDebug() << " Base::Base : ";
    virtualFun();
}

Derived::Derived() {
    m_X = 5;
    m_Y = 13;
    m_Z = 22;
}

void Base::virtualFun() const {
    QString val=QString("{%1,%2}").arg(m_X).arg(m_Y);
    qDebug() << " VF: the opposite of Acid: " << val;
}

void Derived::virtualFun() const {
    QString val=QString("{%1,%2,%3}")
        .arg(m_X).arg(m_Y).arg(m_Z);
    qDebug() << " VF: add some treble: " ;
}

Base::~Base() {
    qDebug() << " ~Base() ";
    virtualFun();
}

Derived::~Derived() {
    qDebug() << " ~Derived() ";
}
```

```
int main() {
    Base *b = new Derived;
    b->virtualFun();
    delete b;
}
```

- 1. Base::virtualFun() is called.
- 2. Calls Derived::virtualFun() using the vtable and runtime binding.
- 3. Base::virtualFun() is called.

In the output that follows, you can see that the derived virtualFun() does not get called from Base::Base() because the base class initializer is inside an object that is not yet a Derived instance.

```
Base::Base:
VF: the opposite of Acid: "[4,12]"
VF: add some treble:
~Derived()
~Base()
VF: the opposite of Acid: "[5,13]"
```

Calling virtual methods from destructors is not recommended either. In the previous output, you can see that the base virtualFun is always called from the base class constructors or destructor. Dynamic binding does not happen inside constructors or destructors. “From a constructor or destructor, virtual methods aren’t. [Meyers].”

### 22.2 Polymorphism and virtual Destructors

When operating on classes in inheritance hierarchies, we often maintain containers of base class pointers that hold addresses of derived objects. Example 22.3 defines a Bank class that has a container of various kinds of Accounts.

### EXAMPLE 22.3 src/derivation/assigcopy/bank.h

```
[ . . . ]
class Account;
class Bank {
public:
    Bank& operator<< (Account* acct);
    ~Bank();
    QString getActListing() const;
```
