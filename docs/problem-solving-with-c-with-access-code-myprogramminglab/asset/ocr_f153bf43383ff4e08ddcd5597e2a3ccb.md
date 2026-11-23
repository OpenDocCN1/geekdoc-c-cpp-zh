and a negative number is returned. If the character from c_string1 is greater than the character from c_string2, then a positive number is returned. (Some implementations of strcmp return the difference of the character encodings, but you should not depend on that.) If the C strings are the same, a 0 is returned. The ordering relationship used for comparing characters is called lexicographic order. The important point to note is that if both strings are all in uppercase or all in lowercase, then lexicographic order is just alphabetic order.

We see that strcmp returns a negative value, a positive value, or zero, depending on whether the C strings compare lexicographically as less, greater, or equal. If you use strcmp as a Boolean expression in an if or a looping statement to test C strings for equality, then the nonzero value will be converted to true if the strings are different, and the zero will be converted to false. Be sure that you remember this inverted logic in your testing for C-string equality. C++ compilers that are compliant with the standard have a safer version of strcmp that has a third argument that gives the maximum number of characters to compare.

The functions strcpy and strcmp are in the library with the header file <cstring>, so to use them you would insert the following near the top of the file:

```
#include <cstring>
```

The functions strcpy and strcmp do not require the following or anything similar (although other parts of your program are likely to require it):

```
using namespace std;
```

# The <cstring> Library

You do not need any include directive or using directive in order to declare and initialize C strings. However, when processing C strings, you inevitably will use some of the predefined string functions in the library <cstring>. So, when using C strings, you will normally give the following include directive near the beginning of the file with your code:

```
#include <cstring>
```

# Other Functions in <cstring>

Display 8.1 contains a few of the most commonly used functions from the library with the header file <cstring>. To use them, you insert the following near the top of the file:

```
#include <cstring>
```

1 As you will see in Chapter 12, the definitions of strcpy and strcmp, and all other string functions in <cstring>, are placed in the global namespace, not in the std namespace, and so no using directive is required.