# ## 12.5 Bitsets

Bitsets model fixed-sized arrays of bits or Boolean values. They are useful to manage sets of flags, where variables may represent any combination of flags. C and old C++ programs usually use type long for arrays of bits and manipulate them with the bit operators, such as &, |, and ~. The class bitset has the advantage that bitsets may contain any number of bits, and additional operations are provided. For example, you can assign single bits and can read and write bitsets as a sequence of 0s and 1s.

Note that you can't change the number of bits in a bitset. The number of bits is the template parameter. If you need a container for a variable number of bits or Boolean values, you can use the class vector<bool> (described in Section 7.3.6, page 281).

The class bitset is defined in the header file <bitset>:

```
#include <bitset>
```

In <bitset>, the class bitset is defined as a class template, with the number of bits as the template parameter:

```
namespace std {
    template <size_t Bits>
    class bitset;
}
```

In this case, the template parameter is not a type but an unsigned integral value (see Section 3.2, page 33, for details about this language feature).

Templates with different template arguments are different types. You can compare and combine bitsets only with the same number of bits.

# ### Recent Changes with C++11

C++98 specified almost all features of bitsets. Here is a list of the most important features added with C++11:

+   - Bitsets now can be initialized by string literals (see Section 12.5.1, page 653).
+   - Conversions to and from numeric values now support type unsigned long long. For this, to_ullong() was introduced (see Section 12.5.1, page 653).
+   - Conversions to and from strings now allow you to specify the character interpreted as set and unset bit.
+   - Member all() is now provided to check whether all bits are set.
+   - To use bitsets in unordered containers, a default hash function is provided (see Section 7.9.2, page 363).