
## 12.5 Bitsets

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

### Recent Changes with C++11

C++98 specified almost all features of bitsets. Here is a list of the most important features added with C++11:

- Bitsets now can be initialized by string literals (see Section 12.5.1, page 653).
- Conversions to and from numeric values now support type unsigned long long. For this, to_ullong() was introduced (see Section 12.5.1, page 653).
- Conversions to and from strings now allow you to specify the character interpreted as set and unset bit.
- Member all() is now provided to check whether all bits are set.
- To use bitsets in unordered containers, a default hash function is provided (see Section 7.9.2, page 363).

## 12.5.1 Examples of Using Bitsets

### Using Bitsets as Sets of Flags

The first example demonstrates how to use bitsets to manage a set of flags. Each flag has a value that is defined by an enumeration type. The value of the enumeration type is used as the position of the bit in the bitset. In particular, the bits represent colors. Thus, each enumeration value defines one color. By using a bitset, you can manage variables that might contain any combination of colors:

```
// contadapt/bitset1.cpp

#include <bitset>
#include <iostream>
using namespace std;

int main()
{
    // enumeration type for the bits
    // - each bit represents a color
    enum Color { red, yellow, green, blue, white, black, ...,
                 numColors };

    // create bitset for all bits/colors
    bitset<numColors> usedColors;

    // set bits for two colors
    usedColors.set(red);
    usedColors.set(blue);

    // print some bitset data
    cout << "bitfield of used colors: " << usedColors << endl;
    cout << "number of used colors: " << usedColors.count() << endl;
    cout << "bitfield of unused colors: " << ~usedColors << endl;

    // if any color is used
    if (usedColors.any()) {
        // loop over all colors
        for (int c = 0; c < numColors; ++c) {
            // if the actual color is used
            if (usedColors[(Color)c]) {
                ...
            }
        }
    }
}
```

### Using Bitsets for I/O with Binary Representation

A useful feature of bitsets is the ability to convert integral values into a sequence of bits, and vice versa. This is done simply by creating a temporary bitset:

```
// contadapt/bitset2.cpp
#include <bitset>
#include <iostream>
#include <string>
#include <limits>
using namespace std;

int main()
{
// print some numbers in binary representation
cout << "267 as binary short: "
<< bitset<numeric_limits<unsigned short>::digits>(267)
<< endl;

cout << "267 as binary long: "
<< bitset<numeric_limits<unsigned long>::digits>(267)
<< endl;

cout << "10,000,000 with 24 bits: "
<< bitset<24>(1e7) << endl;

// write binary representation into string
string s = bitset<42>(12345678).to_string();
cout << "12,345,678 with 42 bits: " << s << endl;

// transform binary representation into integral number
cout << "\"1000101011\" as number: "
<< bitset<10>("1000101011").to_ullong() << endl;
}
```

Depending on the number of bits for short and long long, the program might produce the following output:

```
267 as binary short: 0000000100001011
267 as binary long: 000000000000000000000000100001011
10,000,000 with 24 bits: 100110001001011010000000
12,345,678 with 42 bits: 000000000000000000010111100011000100010101110
"1000101011" as number: 555
```

In this example, the following expression converts 267 into a bitset with the number of bits of type unsigned short (see Section 5.3, page 116, for a discussion of numeric limits):

```
bitset<numeric_limits<unsigned short>::digits>(267)
```

The output operator for bitset prints the bits as a sequence of characters 0 and 1.

You can output bitsets directly or use their value as a string:

```
string s = bitset<42>(12345678).to_string();
```

Note that before C++11, you had to write

```
string s = bitset<42>(12345678).to_string<char, char_traits<char>, allocator<char> >();
```

here because to_string() is a member template, and there were no default values for the template arguments defined.

Similarly, the following expression converts a sequence of binary characters into a bitset, for which to_ullong() yields the integral value:

```
bitset<100>("1000101011")
```

Note that the number of bits in the bitset should be smaller than sizeof(unsigned long long).

The reason is that you get an exception when the value of the bitset can't be represented as unsigned long long.1

Note also that before C++11, you had to convert the initial value to type string explicitly:

```
bitset<100>(string("1000101011"))
```

### 12.5.2 Class bitset in Detail

Due to the thickness of this book, the subsection that presents the members of class bitset<> in detail is provided as a supplementary chapter on the Web site of this book at http://www.cppstdlib.com.

1 Before C++11, type unsigned long was not provided, so you could call only to_ulong() here. to_ulong() is still callable if the number of bits is smaller than sizeof(unsigned long).

This page intentionally left blank

## Chapter 13

## Strings

This chapter presents the string types of the C++ standard library. It describes the basic class template basic_string<> and its standard specializations string, wstring, u16string, and u32string.

Strings can be a source of confusion because it is not clear what the term string means. Does it mean an ordinary character array of type char* (with or without the const qualifier)? Is it an instance of class string<>? Or is it a general name for objects that are kinds of strings? In this chapter, I use the term string for objects of one of the string types in the C++ standard library: string, wstring, u16string, or u32string. For “ordinary strings” of type char* or const char*, I use the term C-string.

Note that with C++98 the type of string literals (such as “hello”) was changed into const char*. However, to provide backward compatibility, there is an implicit but deprecated conversion to char* for them. Strictly speaking, the original type of a literal such as “hello” is const char [6]. But this type automatically converts (decays) to const char*, so you almost always use (and see) const char* in declarations. Nevertheless, when working with templates, the difference might matter because for reference template parameters, decay doesn’t occur unless type trait std::decay() is used (see Section 5.4.2, page 132).

### Recent Changes with C++11

C++98 specified almost all features of the string classes. Here is a list of the most important features added with C++11:

- Strings now provide front() and back() to access the first or last element (see Section 13.2.6, page 671) and shrink_to_fit() to shrink capacity (see Section 13.2.5, page 670).
- Strings now provide convenience functions to convert strings to numeric values and vice versa (see Section 13.2.13, page 681).
- data() and c_str() no longer invalidate references, iterators, and pointers to strings (see Section 13.2.6, page 672).
- Strings now support move semantics (see Section 13.2.9, page 676) and initializer lists (see Section 13.2.8, page 675).
