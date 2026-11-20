
The compiler stitches the code from the header file and the source file together and produces what is called a translation unit. The compiler then uses this file to create an object file. A linker then links object files together to create a program.

We should put the declarations and constants into header files and put definitions and executable code in source files.

### 31.2 Header Guards

Multiple source files might include the same header file. To ensure that our header is included only once in the compilation process, we use the mechanism called header guards. It ensures that our header content is included only once in the compilation process. We surround the code in our header file with the following macros:

```cpp
#ifndef MY_HEADER_H
#define MY_HEADER_H

// header file source code
// goes here

#endif
```

This approach ensures the code inside a header file is included only once during the compilation phase.

### 31.3 Namespaces

So far, we have seen how to group parts of our C++ code into separate files called headers and source files. There is another way we can logically group parts of our C++, and that is through namespaces. A namespace is a scope with a name. To declare a namespace, we write:

```cpp
namespace MyNameSpace
{
}
```

To declare objects in a namespace, we use:

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}
```

To refer to these objects outside the namespace, we use their fully qualified names. This means we use the namespace_name::our_object notation. An example where we define the objects outside the namespace they were declared in:

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}

int main()
{
    MyNameSpace::x = 123;
    MyNameSpace::d = 456.789;
}
```

To introduce an entire namespace into the current scope, we can use the using directive:

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}

using namespace MyNameSpace;

int main()
{
    x = 123;
    d = 456.789;
}
```

If we have several separate namespaces with the same name in our code, this means we are extending that namespace. Example:

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}
namespace MyNameSpace
{
    char c;
    bool b;
}
int main()
{
    MyNameSpace::x = 123;
    MyNameSpace::d = 456.789;
    MyNameSpace::c = 'a';
    MyNameSpace::b = true;
}
```

We now have x, d, c, and b inside our MyNameSpace namespace. We are extending the MyNameSpace, not redefining it.

A namespace can be spread across multiple files, both headers and source files. We will often see production code wrapped into namespaces. It is an excellent mechanism to group the code into namespaces logically.

Two namespaces with different names can hold an object with the same name. Since every namespace is a different scope, they now declare two different unrelated objects with the same name. It prevents name clashes:

```cpp
#include <iostream>
namespace MyNameSpace
{
    int x;
}
namespace MySecondNameSpace
{
    int x;
}

int main()
{
    MyNameSpace::x = 123;
    MySecondNameSpace::x = 456;
    std::cout << "1st x: " << MyNameSpace::x << ", 2nd x: " <<
    MySecondNameSpace::x;
}
```

## CHAPTER 32

## Exercises

### 32.1 Header and Source Files

Write a program that declares an arbitrary function in a header file. The header file is called myheader.h. Define this function inside the main program source file called source.cpp. The main function is also located inside a source.cpp file. Include the header into our source file and invoke the function.

```
myheader.h:
void myfunction(); //function declaration
```

```
source.cpp:
#include "myheader.h" //include the header
#include <iostream>

int main()
{
	myfunction();
}

// function definition
void myfunction()
{
	std::cout << "Hello World from multiple files.";
}
```

### 32.2 Multiple Source Files

Write a program that declares an arbitrary function in a header file. The header file is called mylibrary.h. Define a function inside the source file called mylibrary.cpp. The main function is inside a second source file called source.cpp file. Include the header in both source files and invoke the function.

```
mylibrary.h:
void myfunction(); //function declaration
```

```
mylibrary.cpp:
#include "mylibrary.h"
#include <iostream>
// function definition
void myfunction()
{
    std::cout << "Hello World from multiple files.";
}
```

```
source.cpp:
#include "mylibrary.h"

int main()
{
    myfunction();
}
```

### Explanation:

This program has three files:

- A header file called mylibrary.h where we put our function declaration.
- A source file called mylibrary.cpp where we put our function definition. We include the header file mylibrary.h into mylibrary.cpp source file.
- A source file called source.cpp where the main program is. We also include the mylibrary.h header file into this source file.

Since our header file is included in multiple source files, we should put header guard macros into it. The mylibrary.h file now looks like:

```cpp
#ifndef MY_LIBRARY_H
#define MY_LIBRARY_H

void myfunction();

#endif // MY_LIBRARY_H
```

To compile a program that has multiple source files, with g++ we use:

```
g++ source.cpp mylibrary.cpp
```

Visual Studio IDE automatically handles the multiple file compilation.

### 32.3 Namespaces

Write a program that declares a function inside a namespace and defines the function outside the namespace. Invoke the function in the main program. Namespace and function names are arbitrary.

```cpp
#include <iostream>

namespace MyNameSpace
{
    void myfunction();
}

void MyNameSpace::myfunction()
{
    std::cout << "Hello World from a function inside a namespace.";
}

int main()
{
    MyNameSpace::myfunction();
}
```

### 32.4 Nested Namespaces

Write a program that defines a namespace called A, and another namespace called B, nested inside the namespace A. Declare a function inside a namespace B and define the function outside both namespaces. Invoke the function in the main program. Then, introduce the entire namespace B to the current scope and invoke the function.

```cpp
#include <iostream>

namespace A
{
    namespace B
    {
        void myfunction();
    }
}

void A::B::myfunction()
{
    std::cout << "Hello World from a function inside a nested namespace."
        << "\n";
}

int main()
{
    A::B::myfunction();
    using namespace A::B;
    myfunction();
}
```

## Conversions

Types can be converted to other types. For example, built-in types can be converted to other built-in types. Here we will discuss the implicit and explicit conversions.

### 33.1 Implicit Conversions

Some values can be implicitly converted into each other. This is true for all the built-in types. We can convert char to int, int to double, etc. Example:

```cpp
int main()
{
    char mychar = 64;
    int myint = 123;
    double mydouble = 456.789;
    bool myboolean = true;

    myint = mychar;
    mydouble = myint;
    mychar = myboolean;
}
```

We can also implicitly convert double to int. However, some information is lost, and the compiler will warn us about this. This is called narrowing conversions:

```cpp
int main()
{
    int myint = 123;
    double mydouble = 456.789;

    myint = mydouble; // the decimal part is lost
}
```

When smaller integer types such as char or short are used in arithmetic operations, they get promoted/converted to integers. This is referred to as integral promotion. For example, if we use two chars in an arithmetic operation, both get converted to an integer, and the whole expression is of type int. This conversion happens only inside the arithmetic expression:

```cpp
int main()
{
    char c1 = 10;
    char c2 = 20;

    auto result = c1 + c2; // result is of type int
}
```

Any built-in type can be converted to boolean. For objects of those types, any value other than 0, gets converted to a boolean value of true, and values equal to 0, implicitly convert to a value of false. Example:

```cpp
int main()
{
    char mychar = 64;
    int myint = 0;
    double mydouble = 3.14;
    bool myboolean = true;

    myboolean = mychar; // true
    myboolean = myint; // false
    myboolean = mydouble; // true
}
```

Conversely, a boolean type can be converted to int. The value of true converts to integer value 1 and the value of false converts to integer value of 0.

A pointer of any type can be converted to void* type. An example where we convert a pointer to a void pointer:

```cpp
int main()
{
    int x = 123;
    int* pint = &x;
    void* pvoid = pint;
}
```
