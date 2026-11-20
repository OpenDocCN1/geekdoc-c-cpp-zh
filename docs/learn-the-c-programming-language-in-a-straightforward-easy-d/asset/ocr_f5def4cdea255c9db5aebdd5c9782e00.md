```
// accessing o.c or o.x is undefined behavior at this point
}
```

C++17 introduces a new way of working with unions using the std::variant class template from a <variant> header. This class template offers a type-safe way of storing and accessing a union. To declare a variant using a std::variant, we would write:

```
#include <variant>
int main()
{
    std::variant<char, int, double> myvariant;
}
```

This example defines a variant that can hold three types. When we initialize or assign a value to a variant, an appropriate type is chosen. For example, if we initialize a variant with a character value, the variant will currently hold a char data member. Accessing other members at this point will throw an exception. Example:

```
#include <iostream>
#include <variant>
int main()
{
    std::variant<char, int, double> myvariant{ 'a' }; // variant now holds
    // a char
    std::cout << std::get<0>(myvariant) << '\n'; // obtain a data member by
    // index
    std::cout << std::get<char>(myvariant) << '\n'; // obtain a data member
    // by type
    myvariant = 1024; // variant now holds an int
    std::cout << std::get<1>(myvariant) << '\n'; // by index
    std::cout << std::get<int>(myvariant) << '\n'; // by type
}
```