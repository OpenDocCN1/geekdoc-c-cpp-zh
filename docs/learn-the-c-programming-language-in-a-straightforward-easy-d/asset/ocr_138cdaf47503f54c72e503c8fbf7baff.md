If we have several separate namespaces with the same name in our code, this means we are extending that namespace. Example:

```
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
```

We now have x, d, c, and b inside our MyNameSpace namespace. We are extending the MyNameSpace, not redefining it.

A namespace can be spread across multiple files, both headers and source files. We will often see production code wrapped into namespaces. It is an excellent mechanism to group the code into namespaces logically.

Two namespaces with different names can hold an object with the same name. Since every namespace is a different scope, they now declare two different unrelated objects with the same name. It prevents name clashes:

```
```cpp
#include <iostream>
namespace MyNameSpace
{
    int x;
}
```
```