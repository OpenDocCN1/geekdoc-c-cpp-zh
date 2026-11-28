# Class Template basic_string<>

Inside <string>, class basic_string<> is defined as a basic type for all string types:

```
namespace std {
  template <typename charT,
            typename traits = char_traits<charT>,
            typename Allocator = allocator<charT> >
  class basic_string;
}
```

This class is parametrized by the character type, the traits of the character type, and the memory model:

+   - The first parameter is the data type of a single character.
+   - The optional second parameter is a traits class, which provides all core operations for the characters of the string. Such a traits class specifies how to copy or to compare characters (see Section 16.1.4, page 853, for details). If it is not specified, the default traits class according to the current character type is used. See Section 13.2.15, page 689, for a user-defined class that lets strings behave in a case-insensitive manner.
+   - The third optional argument defines the memory model that is used by the string class. As usual, the default value is the default memory model allocator (see Section 4.6, page 57, and Chapter 19 for details).

# Concrete String Types

The C++ standard library provides a couple of specializations of class basic_string<>:

+   - Class string is the predefined specialization of that template for characters of type char:
+     namespace std {
+       typedef basic_string<char> string;
+     }
+   - For strings that use wider character sets, such as Unicode or some Asian character sets, three other types are predefined (u16string and u32string are provided since C++11):
+     namespace std {
+       typedef basic_string<wchar_t> wstring;
+       typedef basic_string<char16_t> u16string;
+       typedef basic_string<char32_t> u32string;
+     }

See Chapter 16 for details about internationalization.

In the following sections, no distinction is made between these types of strings. The usage and the problems are the same because all string classes have the same interface. So, "string" means any string type: string, wstring, u16string, and u32string. The examples in this book usually use type string because the European and Anglo-American environments are the common environments for software development.