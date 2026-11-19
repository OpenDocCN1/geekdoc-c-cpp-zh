The following example uses **strcmp()** to compare two strings. The input parameters to the function call are the pointers to the two strings to be compared. The strings will be compared character-by-character until a pair of unlike characters is found or until both strings are exhausted. The return (or output) value from the function is an integer, which can be tested against zero. The strings are identical if the value returned is zero. Otherwise, the strings are not identical.

```
#include <iostream>
using namespace std;
#include <cstring>
int main() {
    char a[] = "abcde ";
    char b[] = "bcde ";
    if (!strcmp(a+1, b))
        cout << "Strings are equal ";
    else
        cout << "Strings are not equal ";
    cout << endl;
    return 0;
}
```

In this example, the displayed result will be

Strings are equal

This is because the comparison starts at the second position of the string a and the first position of the string b. A visual comparison shows that the string bcde is being compared in both operands.

In the following example, the function **strcpy()** will be used to make a copy of a string into an array. The input parameters to the function call are the pointer to the output string, followed by the pointer to the input string. The **strcpy()** function is of type **pointer to**