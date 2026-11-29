# S.1.2 Class bitset<> in Detail

The bitset class provides the following operations.

# Create, Copy, and Destroy Operations

For bitsets, some special constructors are defined. However, no special copy constructor, assignment operator, or destructor is defined. Thus, bitsets are assigned and copied with the default operations that copy bitwise.

```
bitset<bits>::bitset ()
```

+   - The default constructor.
+   - Creates a bitset with all bits initialized with zero.
+   - For example:
+     ```
+     bitset<50> flags; // flags: 0000...000000
+     // thus, 50 unset bits
+     ```

```
bitset<bits>::bitset (unsigned long long value)
```

+   - Creates a bitset that is initialized according to the bits of the integral value value.
+   - If the number of bits of value is too small, the leading bit positions are initialized to zero.
+   - Before C++11, the type of value was unsigned long.
+   - For example:
+     ```
+     bitset<50> flags(7); // flags: 0000...000111
+     ```

```
explicit bitset<bits>::bitset (const string& str)
```

```
bitset<bits>::bitset (const string& str, string::size_type str_idx)
```

```
bitset<bits>::bitset (const string& str, string::size_type str_idx, string::size_type str_num)
```

```
bitset<bits>::bitset (const string& str, string::size_type str_idx, string::size_type str_num, string::charT zero)
```

```
bitset<bits>::bitset (const string& str, string::size_type str_idx, string::size_type str_num, string::charT zero, string::charT one)
```

+   - All forms create a bitset that is initialized by the string or substring of str.
+   - The string or substring may contain only the characters '0' and '1' or zero and one.
+   - str_idx is the index of the first character of str that is used for initialization.
+   - If str_num is missing, all characters from str_idx to the end of str are used.
+   - If the string or substring has fewer characters than necessary, the leading bit positions are initialized to zero.