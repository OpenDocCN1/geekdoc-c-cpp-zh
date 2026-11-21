
### Fig. 22.35 | String-search function strchr.

```cpp
// Fig. 22.35: fig22_35.cpp
// Using strchr.
#include <iostream>
#include <cstring> // strchr prototype
using namespace std;

int main()
{
   const char *string1 = "This is a test";
   char character1 = 'a';
   char character2 = 'z';

   // search for character1 in string1
   if ( strchr( string1, character1 ) != NULL )
      cout << "\'" << character1 << "\' was found in \""
           << string1 << "\".\n";
   else
      cout << "\'" << character1 << "\' was not found in \""
           << string1 << "\".\n";

   // search for character2 in string1
   if ( strchr( string1, character2 ) != NULL )
      cout << "\'" << character2 << "\' was found in \""
           << string1 << "\".\n";
   else
      cout << "\'" << character2 << "\' was not found in \""
           << string1 << "\".\n";

   } // end main
```

'a' was found in "This is a test".
'z' was not found in "This is a test".

Function strcspn (Fig. 22.36, line 15) determines the length of the initial part of the string in its first argument that does not contain any characters from the string in its second argument. The function returns the length of the segment.

### Fig. 22.36 | String-search function strcspn.

```cpp
// Fig. 22.36: fig22_36.cpp
// Using strcspn.
#include <iostream>
#include <cstring> // strcspn prototype
using namespace std;

int main()
{
   const char *string1 = "The value is 3.14159";
   const char *string2 = "1234567890";

   cout << "string1 = " << string1 << "\nstring2 = " << string2
        << "\n\nThe length of the initial segment of string1"
        << "\ncontaining no characters from string2 = "
        << strcspn( string1, string2 ) << endl;
} // end main
```

string1 = The value is 3.14159
string2 = 1234567890
The length of the initial segment of string1
containing no characters from string2 = 13

Function strpbrk searches for the first occurrence in its first string argument of any character in its second string argument. If a character from the second argument is found, strpbrk returns a pointer to the character in the first argument; otherwise, strpbrk returns a null pointer. Line 13 of Fig. 22.37 locates the first occurrence in string1 of any character from string2.

### Fig. 22.37 | String-search function strpbrk.

```cpp
// Fig. 22.37: fig22_37.cpp
// Using strpbrk.

#include <iostream>
#include <cstring> // strpbrk prototype
using namespace std;

int main()
{
   const char *string1 = "This is a test";
   const char *string2 = "beware";

   cout << "Of the characters in \"" << string2 << "\"\n"
        << "'" << strpbrk( string1, string2 ) << "' is the first character "
        << "to appear in \"" << string1 << "\"" << endl;
} // end main
```

Of the characters in "beware"
'a' is the first character to appear in
"This is a test"

Function strrchr searches for the last occurrence of the specified character in a string. If the character is found, strrchr returns a pointer to the character in the string; otherwise, strrchr returns 0. Line 15 of Fig. 22.38 searches for the last occurrence of the character 'z' in the string "A zoo has many animals including zebras".

### Fig. 22.38 | String-search function strrchr.

```cpp
// Fig. 22.38: fig22_38.cpp
// Using strrchr.

#include <iostream>
#include <cstring> // strrchr prototype
using namespace std;

int main()
{
   const char *string1 = "A zoo has many animals including zebras";
   char c = 'z';

   cout << "string1 = " << string1 << "\n" << endl;
   cout << "The remainder of string1 beginning with the\n"
      << "'" << c << "' is: " << strrchr( string1, c ) << "\n" << endl;
} // end main
```

string1 = A zoo has many animals including zebras

The remainder of string1 beginning with the
'z' is: "zebras"

Function strspn (Fig. 22.39, line 15) determines the length of the initial part of the string in its first argument that contains only characters from the string in its second argument. The function returns the length of the segment.

### Fig. 22.39 | String-search function strspn.

```cpp
// Fig. 22.39: fig22_39.cpp
// Using strspn.

#include <iostream>
#include <cstring> // strspn prototype
using namespace std;

int main()
{
   const char *string1 = "The value is 3.14159";
   const char *string2 = "aehi lsTuv";

   cout << "string1 = " << string1 << "\nstring2 = " << string2
      << "\n\nThe length of the initial segment of string1\n"
      << "containing only characters from string2 = "
      << strspn( string1, string2 ) << endl;
} // end main
```

string1 = The value is 3.14159
string2 = aehi lsTuv
The length of the initial segment of string1
containing only characters from string2 = 13

Function strstr searches for the first occurrence of its second string argument in its first string argument. If the second string is found in the first string, a pointer to the location of the string in the first argument is returned; otherwise, it returns 0. Line 15 of Fig. 22.40 uses strstr to find the string "def" in the string "abcdefabcdef".

### Fig. 22.40 | String-search function strstr.

```cpp
// Fig. 22.40: fig22_40.cpp
// Using strstr.
#include <iostream>
#include <cstring> // strstr prototype
using namespace std;

int main()
{
   const char *string1 = "abcdefabcdef";
   const char *string2 = "def";

   cout << "string1 = " << string1 << "\nstring2 = " << string2
      << "\n\nThe remainder of string1 beginning with the\n"
      << "first occurrence of string2 is: "
      << strstr( string1, string2 ) << endl;
} // end main
```

string1 = abcdefabcdef
string2 = def
The remainder of string1 beginning with the
first occurrence of string2 is: defabcdef

## 22.11 Memory Functions of the C String-Handling Library

The string-handling library functions presented in this section facilitate manipulating, comparing and searching blocks of memory. The functions treat blocks of memory as arrays of bytes. These functions can manipulate any block of data. Figure 22.41 summarizes the memory functions of the string-handling library. In the function discussions, "object" refers to a block of data. [Note: The string-processing functions in prior sections operate on null-terminated strings. The functions in this section operate on arrays of bytes. The null-character value (i.e., a byte containing 0) has no significance with the functions in this section.]

### Fig. 22.41 | Memory functions of the string-handling library. (Part 1 of 2.)

| Prototype | Description |
|---|---|
| void *memcpy( void *s1, const void *s2, size_t n ) | Copies n characters from the object pointed to by s2 into the object pointed to by s1. A pointer to the resulting object is returned. The area from which characters are copied is not allowed to overlap the area to which characters are copied. |

### Fig. 22.41 | Memory functions of the string-handling library. (Part 2 of 2.)

| Prototype | Description |
| :--- | :--- |
| `void *memmove( void *s1, const void *s2, size_t n )` | Copies n characters from the object pointed to by s2 into the object pointed to by s1. The copy is performed as if the characters were first copied from the object pointed to by s2 into a temporary array, then copied from the temporary array into the object pointed to by s1. A pointer to the resulting object is returned. The area from which characters are copied is allowed to overlap the area to which characters are copied. |
| `int memcmp( const void *s1, const void *s2, size_t n )` | Compares the first n characters of the objects pointed to by s1 and s2. The function returns 0, less than 0, or greater than 0 if s1 is equal to, less than or greater than s2, respectively. |
| `void *memchr( const void *s, int c, size_t n )` | Locates the first occurrence of c (converted to unsigned char) in the first n characters of the object pointed to by s. If c is found, a pointer to c in the object is returned. Otherwise, 0 is returned. |
| `void *memset( void *s, int c, size_t n )` | Copies c (converted to unsigned char) into the first n characters of the object pointed to by s. A pointer to the result is returned. |

The pointer parameters to these functions are declared void *. In Chapter 8, we saw that a pointer to any data type can be assigned directly to a pointer of type void *. For this reason, these functions can receive pointers to any data type. Remember that a pointer of type void * cannot be assigned directly to a pointer of any other data type. Because a void * pointer cannot be dereferenced, each function receives a size argument that specifies the number of characters (bytes) the function will process. For simplicity, the examples in this section manipulate character arrays (blocks of characters).

Function memcpy copies a specified number of characters (bytes) from the object pointed to by its second argument into the object pointed to by its first argument. The function can receive a pointer to any type of object. The result of this function is undefined if the two objects overlap in memory (i.e., are parts of the same object). The program of Fig. 22.42 uses memcpy (line 14) to copy the string in array s2 to array s1.

### Fig. 22.42 | Memory-handling function memcpy. (Part 1 of 2)

```cpp
// Fig. 22.42: fig22_42.cpp
// Using memcpy.
#include <iostream>
#include <cstring> // memcpy prototype
using namespace std;

int main()
{
   char s1[ 17 ] = {};
```
