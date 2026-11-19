A forward class declaration enables you to refer to a symbol without having its full definition available. It is an implicit promise to the compiler that the definition of the class will be #included when it is needed. Classes that are declared but not defined can only be used as types for pointers and references, as long as they are not dereferenced in the file.

We define getParent() in the source code module, egg.cpp, shown in Example 2.15. Notice that the .cpp file can #include both header files without causing a circular dependency between them. The .cpp file has a strong dependency on both headers, while the header files have no dependency on one another.

```
EXAMPLE 2.15 src/circular/goodegg/egg.cpp

#include "chicken.h"
#include "egg.h"

Chicken* Egg::getParent() {
    return new Chicken();
}
```

+   1 Requires definition of Chicken.

Thus, forward class declarations make it possible to define bidirectional relationships, such as the one in Example 2.15, without creating circular #includes. We located the dependencies in the source code modules that actually needed them instead of in the header files.

In Java, you can create circular strong bidirectional dependencies between two (or more) classes. In other words, each class can import and use (dereference references to) the other. This kind of circular dependency makes both classes much more difficult to maintain because changes in either one can break the other. This is one situation where C++ protects the programmer better than Java does: You cannot create such a relationship accidentally.

Java also offers a forward class declaration, but it is rarely used because Java programs do not use separate header and implementation files.

For further details, see Section C.2.

# 2.11 Copy Constructors and Assignment Operators

C++ gives almost god-like powers to the designer of a class. Object “life cycle” management means taking complete control over the behavior of objects during birth,