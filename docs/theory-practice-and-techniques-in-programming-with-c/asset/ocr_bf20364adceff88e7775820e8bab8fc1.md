![](bbox=[0.255, 0.098, 0.743, 0.336])

# ### Template Classes

In order to support various character sets (char and wchar_t in C++98/03; and char16_t, char32_t introduced in C++11), the stream classes are written as template classes, which could be instantiated with an actual character type. Most of the template classes take two type parameters. For example,

```
```cpp
template <class charT, class traits = char_traits<charT> >
class basic_istream;

template <class charT, class traits = char_traits<charT> >
class basic_ostream;
```
```

where:

+   - charT is the character type, such as char or wchar_t;
+   - traits, of another template class char_traits<charT>, defined the properties of the character operations such as the collating sequence (sorting order) of character set.

# ### Template Instantiations and typedef

As mention, the basic_xxx template classes can be instantiated with a character type, such as char and wchar_t. C++ further provides typedef statements to name these classes:

THEORY