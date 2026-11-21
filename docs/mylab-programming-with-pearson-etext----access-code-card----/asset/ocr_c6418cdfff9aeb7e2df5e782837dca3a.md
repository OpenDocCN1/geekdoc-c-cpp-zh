```
int main()
{
   char s[] = "This is a string";

   cout << "s = " << s << "\n" << endl;
   cout << "The remainder of s after character 'r' is found is ""
      << static_cast< char * >( memchr( s, 'r', 16 ) ) << "\"" << endl;
} // end main
```

```
s = This is a string
The remainder of s after character 'r' is found is "ring"
```

Fig. 22.45 | Memory-handling function memchr. (Part 2 of 2).

Function memset copies the value of the byte in its second argument into a specified number of bytes of the object pointed to by its first argument. Line 13 in Fig. 22.46 uses memset to copy 'b' into the first 7 bytes of string1.

```
// Fig. 22.46: fig22_46.cpp
// Using memset.

#include <iostream>
#include <cstring> // memset prototype
using namespace std;

int main()
{
   char string1[ 15 ] = "BBBBBBBBBBBBBBB";

   cout << "string1 = " << string1 << endl;
   cout << "string1 after memset = "
      << static_cast< char * >( memset( string1, 'b', 7 ) ) << endl;
} // end main
```

```
string1 = BBBBBBBBBBBBBBB
string1 after memset = bbbbbbbBBBBBBBB
```

Fig. 22.46 | Memory-handling function memset.

# 22.12 Wrap-Up

This chapter introduced struct definitions, initializing structs and using them with functions. We discussed typedef, using it to create aliases to help promote portability. We also introduced bitwise operators to manipulate data and bit fields for storing data compactly. You learned about the string-conversion functions in <cstdlib> and the string-processing functions in <cstring>. In the next chapter, we discuss additional C++ topics.