
- 13 Scope: ________
- 14 Scope: ________
- 15 Scope: ________

## 20.3 Storage Class

Whenever an object is created, space is allocated in one of four possible places. Each of these places is called a **storage class**.

> **NOTE**
> **Scope** refers to a region of code where an identifier is accessible. **Storage class** refers to a location in memory.

- 1. The **static area**—Global variables, `static` locals, and `static` data members are stored in the static storage area. The lifetime of a static object begins when its object module loads and ends when the program terminates. Used often for pointers, simple types, and string constants, less often for complex objects.

- 2. The **program stack** (automatic storage—`auto`*)—Function parameters, local variables, return values, and other temporary objects are stored on the stack. Stack storage is allocated automatically when an object definition is executed. Objects in this storage area are local to a function or a block of statements.⁵ For local (block-scope) variables, the lifetime is determined by the braces around the code that is executed.

- 3. The **heap** or free storage (dynamic storage)—Objects created via `new`. The lifetime of a heap object is determined entirely by the use of `new` and `delete`. In general, the allocation and freeing of heap objects should be kept inside carefully encapsulated classes.

* The optional keyword `auto` is almost never used.
⁵ Or a member of another object that is.

- 4. Another storage class, left over from C, is called **register**. It is a specialized form of automatic storage that consists of a relatively small quantity of the fastest memory available—usually located on the CPU.

This category of storage can be requested by using the keyword `register` in the variable declaration. Most C++ compilers ignore this keyword and put such variables on the stack but possibly with higher priority for access to register memory. Requesting this storage class for an object means that you cannot take its address with the address-of operator (`&`).

### 20.3.1 Globals, static, and QObject

There are two reasons generally used to justify giving an object global scope:

- 1. It needs a lifetime that is the same as the application.

- 2. It needs to be accessible from several places in the application.

In C++, you should avoid the use of global scope as much as possible and instead use other mechanisms. However, you can still use global scope identifiers for the following:

- • Class names

- • Namespace names

- • The global pointer `qApp`, which points to the running `QApplication` object.

By turning a global object into a `static` class member or a `namespace` member, you can avoid increasing the size of the global namespace while keeping the object accessible to several source code modules.

> **static and QObject**
> 
> When creating `QObject` or other interesting classes,⁶ it is important that their destructors do not get called after `qApp` (the singleton `QApplication`) has been destroyed (i.e., after `main()` is finished).

static QObjects (and other complex objects) that continue to exist after qApp has been destroyed, could have cleanup-code problems. This is because when it is destroyed, qApp takes a lot of other objects with it. In general, you need to have control over the order of destruction of all complex objects. One way to ensure this is to make sure that each QObject allocated on the stack (or on the heap) is a child/grandchild/etc of a QObject that is already on the stack. The QApplication (or its derived instance) is the "rootiest" stack object of them all, so you should try to make it the "last QObject standing." This makes qApp a good choice for "ultimate ancestor" of any orphan QObject in an application.

### 20.3.1.1 Globals and const

The scope of const global variables is slightly different from the scope of regular globals. A global object that has been declared const has file scope, by default. Unlike static objects declared outside of all blocks, it is possible to export a global const to other files by declaring it extern at the point where it is initialized. For example, in one file, you could have the code in Example 20.8.

### EXAMPLE 20.8 src/const/globals/chunk1.cpp

```cpp
const int NN = 10;        // file scope
const int MM = 44;        // file scope
extern const int QQ = 7;  // can be accessed from other files

int main() {
  // NN = 12;            // error
  // int array[NN];      // okay
  // QQ++;               // error
  double darray[QQ];      // error
  return 0;
}
```

In another file, you might have the code in Example 20.9

### EXAMPLE 20.9 src/const/globals/chunk2.cpp

```cpp
extern const int NN = 22;  // a different constant
extern const int MM;       // error
// declare global constant - storage allocated elsewhere
extern const int QQ;       // external declaration

void newFunction() {
    int x = QQ + NN;
}
```

Example 20.9 has a const int NN that is separate and distinct from the const with the same name in Example 20.8. Example 20.9 can share the use of the const int QQ because of the extern modifier. Example 20.9 cannot access the file scope const NN by declaring NN with the extern modifier.

### 20.3.2 Exercises: Storage Class

In Example 20.10, identify the scope/storage class of each object's creation/definition. If there is a name clash, describe the error.

### EXAMPLE 20.10 src/storage/storage.cpp

```cpp
#include <QString>

int i;
static int j;
extern int k;
const int l=10;
extern const int m=20;

class Point
{
public:
    QString name;
    QString toString() const;
private:
    static int count;
    int x, y;
};

int Point::count = 0;

QString Point::toString() const {
    return QString("%1,%2").arg(x).arg(y);
/* Scope: ______      Storage class: ______ */
}

int main(int argc, char** argv)
{
   int j;
   register int d;
   int* ip = 0;
   ip = new int(4);
   Point p;
   Point* p2 = new Point();
}
```

| Line | Scope | Storage class |
|------|-------|---------------|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | S/SC of argc and argv: | |
| 11 | | |
| 12 | | |
| 13 | | |
| 14 | | |
| 15 | | |

## 20.4 Namespaces

In C and C++ there is one global scope that contains

- - The names of all global functions and variables
- - Class and type names that are commonly available to all programs

Classes are one way of grouping names (members) under a common heading (the classname), but sometimes it is desirable to have a higher-level grouping of names.

The namespace mechanism provides a way to partition the global scope into individually named sub-scopes. This helps avoid naming conflicts that can arise when developing a program that uses modules with name conflicts. The syntax for defining a namespace is

```cpp
namespace namespaceName { decl1, decl2, ... }
```

Any legal identifier can be used for the optional namespaceName. Example 20.11 and Example 20.12 define two separate namespaces in different files, each containing functions with the same name.

### EXAMPLE 20.11 src/namespace/a.h

```cpp
#include <iostream>
namespace A {
    using namespace std;
    void f() {
        cout << "f from A\n";
    }

    void g() {
        cout << "g from A\n";
    }
}
```

### EXAMPLE 20.12 src/namespace/b.h

```cpp
#include <iostream>
namespace B {
    using namespace std;
    void f() {
        cout << "f from B\n";
    }

    void g() {
        cout << "g from B\n";
    }
}
```

Example 20.13 includes both header files and uses scope resolution to call functions declared in either file.

### EXAMPLE 20.13 src/namespace/namespace1.cc

```cpp
#include "a.h"
#include "b.h"

int main() {
    A::f();
    B::g();
}
```

### Output:

f from A
g from B

The using keyword enables individual members of a namespace to be referenced without scope resolution. The syntax can take two forms:

- 1. The using directive

```cpp
using namespace namespaceName
```

imports the entire namespace into the current scope.

- 2. The using declaration

```cpp
using namespaceName::identifier
```

imports a particular identifier from that namespace into the current scope.

Care must be exercised to make sure that ambiguities are not produced when identifiers are present in more than one included namespace. We show an example of such an ambiguous function call in Example 20.14.

### EXAMPLE 20.14 src/namespace/namespace2.cc

```cpp
#include "a.h"
#include "b.h"

int main() {
    using A::f;
    F();
    using namespace B;
}
```
