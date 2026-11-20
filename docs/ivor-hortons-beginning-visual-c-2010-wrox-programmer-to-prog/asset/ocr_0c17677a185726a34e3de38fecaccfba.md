outside this namespace, the name must be qualified by the namespace name, myStuff, or have a using declaration that identifies that the name is from the myStuff namespace.

You can't declare a namespace inside a function. It's intended to be used the other way around; you use a namespace to contain functions, global variables, and other named entities such as classes in your program. You must not put the definition of main() in a namespace, though. The function main() is where execution starts, and it must always be at global namespace scope; otherwise, the compiler won't execute it.

You could put the variable value in the previous example in a namespace:

```
```cpp
// Ex2_09.cpp
// Declaring a namespace
#include <iostream>
namespace myStuff
{
   int value = 0;
}

int main()
{
   std::cout << "* enter an integer: ";
   std::cin >> myStuff::value;
   std::cout << "\nYou entered " << myStuff::value
             << std::endl;
   return 0;
}
```

code snippet Ex2_09.cpp
```

The myStuff namespace defines a scope, and everything within the namespace scope is qualified with the namespace name. To refer to a name declared within a namespace from outside, you must qualify it with the namespace name. Inside the namespace scope, any of the names declared within it can be referred to without qualification — they are all part of the same family. Now, you must qualify the namespace value with myStuff, the name of our namespace. If not, the program will not compile. The function main() now refers to names in two different namespaces, and in general, you can have as many namespaces in your program as you need. You could remove the need to qualify value by adding a using directive:

```
```cpp
// Ex2_10.cpp
// Using a using directive
#include <iostream>
namespace myStuff
{
   int value = 0;
}

using namespace myStuff;   // Make all the names in myStuff available

int main()
{
```
```