Requires: pos shall be valid.
Returns: true if the bit at position pos in *this has the value one, otherwise false.
Throws: Nothing.
bitset<>::reference operator[](size_t pos);

Requires: pos shall be valid.
Returns: An object of type bitset<>::reference such that (*this)[pos] == this->test(pos), and such that (*this)[pos] = val is equivalent to this->set(pos, val).
Throws: Nothing.
Remark: For the purpose of determining the presence of a data race (1.10), any access or update through the resulting reference potentially accesses or modifies, respectively, the entire underlying bitset.

# 20.5.3 bitset hash support

```
template <size_t N> struct hash<bitset<> >;
```

Requires: The template specialization shall meet the requirements of class template hash (20.8.12).

# 20.5.4 bitset operators

```
bitset<>& operator[](const bitset<>& lhs, const bitset<>& rhs) noexcept;
```

Returns: bitset<>(lhs) &= rhs.

```
bitset<>& operator|(const bitset<>& lhs, const bitset<>& rhs) noexcept;
```

Returns: bitset<>(lhs) |= rhs.

```
bitset<>& operator^(const bitset<>& lhs, const bitset<>& rhs) noexcept;
```

Returns: bitset<>(lhs) ^= rhs.

```
template <class charT, class traits, size_t N>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& is, bitset<>& x);
```

A formatted input function (27.7.2.2).

Effects: Extracts up to N characters from is. Stores these characters in a temporary object str of type basic_string<charT, traits>, then evaluates the expression x = bitset<N>(str). Characters are extracted and stored until any of the following occurs:

+   N characters have been extracted and stored;

+   end-of-file occurs on the input sequence;

+   the next input character is neither is.widen('0') nor is.widen('1') (in which case the input character is not extracted).

If no characters are stored in str, calls is.setstate(ios_base::failbit) (which may throw ios_base::failure (27.5.5.4)).

Returns: is.

§ 20.5.4