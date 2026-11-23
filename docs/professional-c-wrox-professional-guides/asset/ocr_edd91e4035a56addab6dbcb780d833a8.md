![](bbox=[0.105, 0.105, 0.155, 0.185])

```
void f();
int main()
{
    f();
    return 0;
}
```

Code snippet from Static/FirstFile.cpp

Note that this file provides a prototype for f(), but doesn't show the definition.

Here is AnotherFile.cpp:

![](bbox=[0.105, 0.325, 0.155, 0.405])

```
#include <iostream>
using namespace std;
void f();
void f()
{
    cout << "f\n";
}
```

Code snippet from Static/AnotherFile.cpp

This file provides both a prototype and a definition for f(). Note that it is legal to write prototypes for the same function in two different files. That's precisely what the preprocessor does for you if you put the prototype in a header file that you #include in each of the source files. The reason to use header files is that it's easier to maintain (and keep synchronized) one copy of the prototype. However, for this example we don't use a header file.

Each of these source files compiles without error, and the program links fine: because f() has external linkage, main() can call it from a different file.

However, suppose you apply static to the f() prototype in AnotherFile.cpp. Note that you don't need to repeat the static keyword in front of the definition of f(). As long as it precedes the first instance of the function name, there is no need to repeat it

![](bbox=[0.105, 0.705, 0.155, 0.785])

```
#include <iostream>
using namespace std;
static void f();
void f()
{
    cout << "f\n";
}
```

Code snippet from Static/AnotherFile.cpp

Now each of the source files compiles without error, but the linker step fails because f() has internal (static) linkage, making it unavailable from FirstFile.cpp. Some compilers issue a warning when static methods are defined but not used in that source file (implying that they shouldn't be static, because they're probably used elsewhere).