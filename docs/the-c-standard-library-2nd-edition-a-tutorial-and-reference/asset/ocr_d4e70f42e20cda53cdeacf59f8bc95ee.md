+   • For example:
+     `bitset<50> b;`
+     `std::string s;`
+     `...`
+     `... = b.to_string();`

+   • This is a function template that is parametrized only by the return type, which before C++11 had no default values. Thus, according to the language rules before C++11, you had to write the following:
+     `s = b.to_string<char, char_traits<char>, allocator<char> >()`

# Input/Output Operations

```
`istream& operator >> (istream& strm, bitset<bits>& bits)`
```

+   • Reads into `bits` a bitset as a character sequence of characters '0' and '1'.

+   • Reads until any one of the following happens:
+     – At most, `bits` characters are read.
+     – End-of-file occurs in `strm`.
+     – The next character is neither '0' nor '1'.

+   • Returns `strm`.

+   • If the number of bits read is less than the number of bits in the bitset, the bitset is filled with leading zeros.

+   • If it can't read any character, this operator sets `ios::failbit` in `strm`, which might throw the corresponding exception (see Section 15.4.4, page 762).

```
`ostream& operator << (ostream& strm, const bitset<bits>& bits)`
```

+   • Writes `bits` converted into a string that contains the binary representation (thus, as a sequence of '0' and '1').

+   • Uses `to_string()` (see Section S.1.2, page 1112) to create the output characters.

+   • Returns `strm`.

+   • See Section 12.5.1, page 652, for an example.

# Hash Support

Since C++11, class `bitset<>` provides a specialization for a hash function:

```
namespace std {
 template <size_t N> struct hash<bitset<N>> ;
}
```

See Section 7.9.2, page 363, for details.