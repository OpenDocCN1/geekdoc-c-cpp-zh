```
#include <iostream>
#include <string>
int main()
{
    std::string s1 = "Hello";
    if (s1 == "Hello")
```

# CHAPTER 13 INTRODUCTION TO STRINGS

Comparing a string to another string is done using the equality operator ==:

```
#include <iostream>
#include <string>
int main()
{
    std::string s1 = "Hello";
    std::string s2 = "World.";
    if (s1 == s2)
    {
        std::cout << "The strings are equal.";
    }
    else
    {
        std::cout << "The strings are not equal.";
    }
}
```

# 13.5 String Input

Preferred way of accepting a string from the standard input is via the std::getline function which takes std::cin and our string as parameters: