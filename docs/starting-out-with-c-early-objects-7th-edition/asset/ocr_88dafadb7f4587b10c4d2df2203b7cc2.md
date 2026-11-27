This statement increases the address in `strptr`. This causes `strptr` to point to the next character in the string. Then the loop starts over. When `strPtr` finally reaches the null terminator, the loop terminates and the function returns the value in count.

# 12.10 What is the output of the following program:

```
```cpp
#include <iostream>
using namespace std;
// Function prototype
void countStar(const char *);
int main()
{
    char str1[] = "The Tallest Twin Towers";
    char *str2 = str1;
    countStar(str2);
    return 0;
}
// Definition of function countStar
void countStar(const char *str)
{
    int step = 0;
    while (*(str+step) != '\0')
    {
        if (*(str+step) == 'T')
            *(str+step) = 't';
        step++;
    }
}
```
```

# 12.7 More About the C++ string Class

From an ease-of-programming point of view, the standard library string class offers several advantages over C-strings. As you have seen in previous chapters, C-strings are arrays of several member functions and overloaded operators. These simplify tasks, such as string assignment and concatenation. However, C-strings are difficult and tedious to perform with C-strings. In this section we review some basic operations with strings, then discuss some of the string class's member