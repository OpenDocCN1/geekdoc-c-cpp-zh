Now that you've learned all about this use of `static`, you will be happy to know that the C++ committee finally realized that `static` was too overloaded, and deprecated this particular use of the keyword. That means it continues to be part of the standard for now, but is not guaranteed to be in the future. However, much legacy C++ code still uses `static` in this way.

The supported alternative is to employ *anonymous namespaces* to achieve the same effect. Instead of marking a variable or function `static`, wrap it in an unnamed namespace like this:

![](bbox=[0.05, 0.24, 0.1, 0.28])

```
```cpp
#include <iostream>
using namespace std;
namespace {
void f(){
void g(){
{
cout << "\n";
}
}
}
```
```

Code snippet from AnonymousNamespaces\\AnotherFile.cpp

Entities in an anonymous namespace can be accessed anywhere following their declaration in the same source file, but cannot be accessed from other source files. These semantics are the same as those obtained with the `static` keyword.

# # The extern Keyword

A related keyword, `extern`, seems like it should be the opposite of `static`, specifying external linkage for the names it precedes. It can be used that way in certain cases. For example, `const`s and `typedef`s have internal linkage by default. You can use `extern` to give them external linkage.

However, `extern` has some complications. When you specify a name as `extern`, the compiler treats it as a declaration, not a definition. For variables, this means the compiler doesn't allocate space for the variable. You must provide a separate definition line for the variable without the `extern` keyword. For example:

![](bbox=[0.05, 0.68, 0.1, 0.72])

```
```cpp
extern int x;
int x = 3;
```
```

Code snippet from Extern\\AnotherFile.cpp

Alternatively, you can initialize `x` in the `extern` line, which then serves as the declaration and definition:

![](bbox=[0.05, 0.82, 0.1, 0.86])

```
```cpp
extern int x = 3;
```
```

Code snippet from Extern\\AnotherFile.cpp