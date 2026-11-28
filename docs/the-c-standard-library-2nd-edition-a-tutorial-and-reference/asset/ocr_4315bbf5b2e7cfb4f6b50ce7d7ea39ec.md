```
bitset<bts> bitset<bts>::operator<< (size_t num) const
```

+   Returns a new bitset that has all bits shifted to the left by num position.

```
bitset<bts> bitset<bts>::operator>> (size_t num) const
```

+   Returns a new bitset that has all bits shifted to the right by num position.

```
bitset<bts> operator& (const bitset<bts>& bits1, const bitset<bts>& bits2)
```

+   Returns the bitwise computing of operator AND of bits1 and bits2.

+   Returns a new bitset that has only those bits set in bits1 and in bits2.

```
bitset<bts> operator| (const bitset<bts>& bits1, const bitset<bts>& bits2)
```

+   Returns the bitwise computing of operator OR of bits1 and bits2.

+   Returns a new bitset that has only those bits set in bits1 or in bits2.

```
bitset<bts> operator^ (const bitset<bts>& bits1, const bitset<bts>& bits2)
```

+   Returns the bitwise computing of operator exclusive-OR of bits1 and bits2.

+   Returns a new bitset that has only those bits set in bits1 and not set in bits2 or vice versa.

# Operations for Type Conversions

```
unsigned long bitset<bts>::to_ulong () const
```

+   Returns the integral value that the bits of the bitset represent.

+   Throws overflow_error if the integral value can't be represented by type unsigned long.

```
unsigned long long bitset<bts>::to_ullong () const
```

+   Returns the integral value that the bits of the bitset represent.

+   Throws overflow_error if the integral value can't be represented by type unsigned long long.

+   Provided since C++11.

```
string bitset<bts>::to_string () const
string bitset<bts>::to_string (charT zero) const
string bitset<bts>::to_string (charT zero, charT one) const
```

+   Returns a string that contains the value of the bitset as a binary representation written with characters '0' for unset bits and '1' for set bits.

+   The order of the characters is equivalent to the order of the bits with descending index.

+   Parameters zero and one are provided since C++11.