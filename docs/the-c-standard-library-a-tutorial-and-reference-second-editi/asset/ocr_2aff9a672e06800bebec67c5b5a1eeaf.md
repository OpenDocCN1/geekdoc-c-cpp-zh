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
string s = bitset<42>(12345678).to_string<char,char_traits<char>,
allocator<char> >();
```

here because to_string() is member template, and there were no default values for the template arguments defined.

Similarly, the following expression converts a sequence of binary characters into a bitset, for which to_ullong() yields the integral value:

```
bitset<100>("1000101011")
```

Note that the number of bits in the bitset should be smaller than sizeof (unsigned long long).

The reason is that you get an exception when the value of the bitset can't be represented as unsigned long long.

Note also that before C++11, you had to convert the initial value to type string explicitly:

```
bitset<100>(string("1000101011"))
```

# 12.5.2 Class bitset in Detail

Due to the thickness of this book, the subsection that presents the members of class bitset<> in detail is provided as a supplementary chapter on the Web site of this book at http://www.cppstdlib.com

1 Before C++11, type unsigned long was not provided, so you could call only to_ulong() here. to_ulong() is still callable if the number of bits is smaller than sizeof(unsigned long).