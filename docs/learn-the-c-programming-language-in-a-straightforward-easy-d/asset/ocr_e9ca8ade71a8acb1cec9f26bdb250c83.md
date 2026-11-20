Write a program that defines the main string with a value of "Hello C++ World." and checks if a substring "C++" is found in the main string.

```
```cpp
#include <iostream>
#include <string>

int main()
{
    std::string s = "Hello C++ World.";
    std::string mysubstring = "C++";
    auto mysubstringfound = s.find(mysubstring);
```
```

```
```cpp
if (mysubstringfound != std::string::npos)
{
    std::cout << "Substring found at position: " << mysubstringfound <<
    '\n';
}
else
{
    std::cout << "Substring was not found." << '\n';
}
}
```
```

Both the 'C' character and the "C++" substring start at the same position in our main string. That is why both examples yield a value of 6.

Instead of typing the lengthy std::string::size_type type for our characterfound and mysubstringfound variables, we used the auto specifier to deduce the type for us automatically.

# 15.9 Automatic Type Deduction

Write a program that automatically deduces the type for char, int, and double objects based on the initializer used. Print out the values afterward.

```
```cpp
#include <iostream>

int main()
{
```
```