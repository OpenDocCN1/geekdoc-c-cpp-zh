```
#include <string>
int main()
{
    std::string s = "Hello World.";
    std::cout << s;
}
```

# CHAPTER 13 INTRODUCTION TO STRINGS

# 13.2 Concatenating Strings

We can add a string literal to our string using the compound operator +=:

```
#include <iostream>
#include <string>
int main()
{
    std::string s = "Hello ";
    s += "World";
    std::cout << s;
}
```

We can add a character to our string using the += operator:

```
#include <iostream>
#include <string>
int main()
{
    std::string s = "Hello";
    char c = '!';
    s += c;
    std::cout << s;
}
```

We can add another string to our string using the + operator. We say we concatenate the strings:

```
#include <iostream>
#include <strin
```