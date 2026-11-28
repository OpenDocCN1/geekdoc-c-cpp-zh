

```cpp
#include <string>
#include <vector>

// convert string to wstring
std::wstring to_wstring (const std::string& str,
    const std::locale& loc = std::locale())
{
    std::vector<wchar_t> buf(str.size());
    std::use_facet<std::ctype<wchar_t>>(loc).widen(str.data(),
        str.data() + str.size(),
        buf.data());
    return std::wstring(buf.data(), buf.size());
}
```

```cpp
// convert wstring to string with '?' as default character
std::string to_string (const std::wstring& str,
    const std::locale& loc = std::locale())
{
    std::vector<char> buf(str.size());
    std::use_facet<std::ctype<wchar_t>>(loc).narrow(str.data(),
        str.data() + str.size(),
        '?', buf.data());
    return std::string(buf.data(), buf.size());
}
```

You call these functions as follows:

```cpp
// i18n/wstring2string.cpp
#include <string>
#include <iostream>
#include "wstring2string.hpp"

int main()
{
    std::string s = "hello, world\n";
    std::wstring ws = to_wstring(s);
    std::wcout << ws;
    std::cout << to_string(ws);
}
```

Class ctype derives from the class ctype_base. This class is used only to define an enumeration called mask. This enumeration defines values that can be combined to form a bitmask used for testing character properties. The values defined in ctype_base are shown in Table 16.23. The functions for character classification all take a bitmask as an argument, which is formed by combinations of the values defined in ctype_base. To create bitmasks as needed, you can use the operators for bit manipulation (|, &, ^, and ~). A character matches this mask if it is any of the characters identified by the mask.

| Value | Meaning |
| :--- | :--- |
| ctype_base::alnum | 测试字母和数字（等效于 alpha\|digit） |
| ctype_base::alpha | 测试字母 |
| ctype_base::blank | 测试空格或制表符（自 C++11 起） |
| ctype_base::cntrl | 测试控制字符 |
| ctype_base::digit | 测试十进制数字 |
| ctype_base::graph | 测试标点字符、字母和数字（等效于 alnum\|punct） |
| ctype_base::lower | 测试小写字母 |
| ctype_base::print | 测试可打印字符 |
| ctype_base::punct | 测试标点字符 |
| ctype_base::space | 测试空白字符 |
| ctype_base::upper | 测试大写字母 |
| ctype_base::xdigit | 测试十六进制数字 |

Table 16.23. ctype<> 使用的字符掩码值

## 类型 char 的 ctype<> 特化

For better performance of the character classification functions, the facet ctype is specialized for the character type char. This specialization does not delegate the functions dealing with character classification (is(), scan_is(), and scan_not()) to corresponding virtual functions. Instead, these functions are implemented inline using a table lookup. For this case, additional members are provided (Table 16.24).

| Expression | Effect |
| :--- | :--- |
| ctype<char>::table_size | 返回表的大小（>=256） |
| ctype<char>::classic_table() | 返回“classic”C 区域设置的表 |
| ctype<char>::table(table, del=false) | 使用表 table 创建 facet |
| ct.table() | 返回 facet ct 的当前表 |

Table 16.24. ctype<char> 的额外成员

6 Before C++11, ctype<char>::table() and ctype<char>::classic_table() were accidentally specified to be protected instead of public members.

Manipulating the behavior of these functions for specific locales is done with a corresponding table of masks that is passed as a constructor argument:

```cpp
// create and initialize the table
std::ctype_base::mask mytable[std::ctype<char>::table_size] = {
    ...
};

```

```cpp
// use the table for the ctype<char> facet ct
std::ctype<char> ct(mytable, false);
```

This code constructs a ctype<char> facet that uses the table mytable to determine the character class of a character. More precisely, the character class of the character c is determined by mytable(static_cast<unsigned char>(c))

The static member table_size is a constant defined by the library implementation and gives the size of the lookup table. This size is at least 256 characters. The second optional argument to the constructor of ctype<char> indicates whether the table should be deleted if the facet is destroyed. If it is true, the table passed to the constructor is released by using delete[] when the facet is no longer needed.

The member function table() is a protected member function that returns the table that is passed as the first argument to the constructor. The static protected member function classic_table() returns the table that is used for character classification in the classic C locale.

## 字符分类的全局便捷函数

Convenient use of the ctype<> facets is provided by predefined global functions. Table 16.25 lists all the global functions. Note that for regular expressions, the same character classifications are possible (see Section 14.8, page 738).

For example, the following expression determines whether the character c is a lowercase letter in the locale loc:

```cpp
std::islower(c, loc)
```

It returns a corresponding value of type bool.

The following expression returns the character c converted into an uppercase letter if c is a lowercase letter in the locale loc:

```cpp
std::toupper(c, loc)
```

If c is not a lowercase letter, the first argument is returned unmodified.

The expression

```cpp
std::islower(c, loc)
```

is equivalent to the following expression:

```cpp
std::use_facet<std::ctype<char>>(loc).is(std::ctype_base::lower, c)
```

This expression calls the member function is() of the facet ctype<char>. is() determines whether the character c fulfills any of the character properties that are passed as the bitmask in the

| Function | Effect |
| :--- | :--- |
| `isalnum(c, loc)` | 返回 `c` 是否为字母或数字（等效于 `isalpha() \|\| isdigit()`） |
| `isalpha(c, loc)` | 返回 `c` 是否为字母 |
| `isblank(c, loc)` | 返回 `c` 是否为空格或制表符（自 C++11 起） |
| `iscntrl(c, loc)` | 返回 `c` 是否为控制字符 |
| `isdigit(c, loc)` | 返回 `c` 是否为数字 |
| `isgraph(c, loc)` | 返回 `c` 是否为可打印的非空白字符（等效于 `isalnum() \|\| ispunct()`） |
| `islower(c, loc)` | 返回 `c` 是否为小写字母 |
| `isprint(c, loc)` | 返回 `c` 是否为可打印字符（包括空白字符） |
| `ispunct(c, loc)` | 返回 `c` 是否为标点字符（即，它是可打印的，但不是空格、数字或字母） |
| `isspace(c, loc)` | 返回 `c` 是否为空白字符 |
| `isupper(c, loc)` | 返回 `c` 是否为大写字母 |
| `isxdigit(c, loc)` | 返回 `c` 是否为十六进制数字 |
| `tolower(c, loc)` | 将 `c` 从大写字母转换为小写字母 |
| `toupper(c, loc)` | 将 `c` 从小写字母转换为大写字母 |

Table 16.25. 字符分类的全局便捷函数

first argument. The values for the bitmask are defined in the class ctype_base. See Section 13.2.14, page 688, and Section 15.13.3, page 833, for examples of the use of these convenience functions.

The global convenience functions for character classification correspond to C functions that have the same name but only the first argument. They are defined in <ctype> and <ctype.h> and always use the current global C locale.7 Their use is even more convenient:

```cpp
if (std::isdigit(c)) {
... }
```

However, by using them, you can't use different locales in the same program. Also, you can't use a user-defined ctype facet using the C function. See Section 13.2.14, page 684, for an example that demonstrates how to use these C functions to convert all characters of a string to uppercase letters.

It is important to note that the C++ convenience functions should not be used in code sections where performance is crucial. It is much faster to obtain the corresponding facet from the locale and to use the functions on this object directly. If many characters are to be classified according to the same locale, this can be improved even more, at least for non-char characters. The function is(beg, end, vec) can be used to determine the masks for typical characters: This function determines for each character in the range [beg,end) a mask that describes the properties of the character.

7 This locale is identical to the global C++ locale only if the last call to locale::global() was with a named locale and if there was no call to setlocale() since then. Otherwise, the locale used by the C functions is different from the global C++ locale.

