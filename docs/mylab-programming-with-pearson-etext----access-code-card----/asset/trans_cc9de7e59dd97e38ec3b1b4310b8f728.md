

### 图 22.35 | 字符串搜索函数 strchr.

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

在 "This is a test" 中找到了 'a'。
在 "This is a test" 中未找到 'z'。

函数 strcspn（图 22.36，第 15 行）确定其第一个参数中字符串初始部分的长度，该部分不包含来自第二个参数中字符串的任何字符。该函数返回该段的长度。

### 图 22.36 | 字符串搜索函数 strcspn.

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
string1 的初始段的长度
不包含来自 string2 的任何字符 = 13

函数 strpbrk 在其第一个字符串参数中搜索第二个字符串参数中任何字符的第一次出现。如果找到来自第二个参数的字符，strpbrk 返回指向第一个参数中该字符的指针；否则，strpbrk 返回空指针。图 22.37 的第 13 行定位 string1 中来自 string2 的任何字符的第一次出现。

### 图 22.37 | 字符串搜索函数 strpbrk.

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

在 "beware" 的字符中
'a' 是出现在
"This is a test" 中的第一个字符

函数 strrchr 在字符串中搜索指定字符的最后一次出现。如果找到该字符，strrchr 返回指向字符串中该字符的指针；否则，strrchr 返回 0。图 22.38 的第 15 行在字符串 "A zoo has many animals including zebras" 中搜索字符 'z' 的最后一次出现。

### 图 22.38 | 字符串搜索函数 strrchr.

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

string1 从
'z' 开始的其余部分为："zebras"

函数 strspn（图 22.39，第 15 行）确定其第一个参数中字符串初始部分的长度，该部分仅包含来自第二个参数中字符串的字符。该函数返回该段的长度。

### 图 22.39 | 字符串搜索函数 strspn.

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
string1 的初始段的长度
仅包含来自 string2 的字符 = 13

函数 strstr 在其第一个字符串参数中搜索其第二个字符串参数的第一次出现。如果在第一个字符串中找到第二个字符串，则返回指向第一个参数中该字符串位置的指针；否则，返回 0。图 22.40 的第 15 行使用 strstr 在字符串 "abcdefabcdef" 中查找字符串 "def"。

### 图 22.40 | 字符串搜索函数 strstr.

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
string1 从
string2 的第一次出现开始的其余部分为：defabcdef

## 22.11 C 字符串处理库的内存函数

本节介绍的字符串处理库函数有助于操作、比较和搜索内存块。这些函数将内存块视为字节数组。这些函数可以操作任何数据块。图 22.41 总结了字符串处理库的内存函数。在函数讨论中，“object”指一个数据块。[注：前面各节中的字符串处理函数作用于以空字符结尾的字符串。本节中的函数作用于字节数组。空字符值（即包含 0 的字节）与本节中的函数无关。]

### 图 22.41 | 字符串处理库的内存函数。（第 1 部分，共 2 部分。）

| 原型 | 描述 |
|---|---|
| void *memcpy( void *s1, const void *s2, size_t n ) | 将由 s2 指向的对象中的 n 个字符复制到由 s1 指向的对象中。返回指向结果对象的指针。不允许字符被复制的区域与字符被复制到的区域重叠。 |

### 图 22.41 | 字符串处理库的内存函数。（第 2 部分，共 2 部分。）

| 原型 | 描述 |
| :--- | :--- |
| `void *memmove( void *s1, const void *s2, size_t n )` | 将由 s2 指向的对象中的 n 个字符复制到由 s1 指向的对象中。复制操作仿佛先将字符从由 s2 指向的对象复制到一个临时数组，然后再从临时数组复制到由 s1 指向的对象中。返回指向结果对象的指针。允许字符被复制的区域与字符被复制到的区域重叠。 |
| `int memcmp( const void *s1, const void *s2, size_t n )` | 比较由 s1 和 s2 指向的对象的前 n 个字符。如果 s1 等于、小于或大于 s2，函数分别返回 0、小于 0 或大于 0。 |
| `void *memchr( const void *s, int c, size_t n )` | 在由 s 指向的对象的前 n 个字符中定位 c（转换为 unsigned char）的第一次出现。如果找到 c，则返回指向对象中 c 的指针。否则，返回 0。 |
| `void *memset( void *s, int c, size_t n )` | 将 c（转换为 unsigned char）复制到由 s 指向的对象的前 n 个字符中。返回指向结果的指针。 |

这些函数的指针参数声明为 void *。在第 8 章中，我们看到任何数据类型的指针都可以直接赋值给类型为 void * 的指针。因此，这些函数可以接收任何数据类型的指针。请记住，类型为 void * 的指针不能直接赋值给任何其他数据类型的指针。因为 void * 指针不能被解引用，每个函数都接收一个 size 参数，用于指定函数将处理的字符（字节）数量。为简单起见，本节中的示例操作字符数组（字符块）。

函数 memcpy 将其第二个参数所指向对象中的指定数量的字符（字节）复制到其第一个参数所指向的对象中。该函数可以接收任何类型对象的指针。如果两个对象在内存中重叠（即，是同一对象的部分），则此函数的结果未定义。图 22.42 的程序使用 memcpy（第 14 行）将数组 s2 中的字符串复制到数组 s1。

### 图 22.42 | 内存处理函数 memcpy。（第 1 部分，共 2 部分）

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

