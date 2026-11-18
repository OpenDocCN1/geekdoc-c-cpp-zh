```
bitset<N>& reset() noexcept;
16 Effects: Resets all bits in *this.
17 Returns: *this.
```

```
bitset<N>& reset(size_t pos);
18 Throws: out_of_range if pos does not correspond to a valid bit position.
19 Effects: Resets the bit at position pos in *this.
20 Returns: *this.
```

```
bitset<N> operator~() const noexcept;
21 Effects: Constructs an object x of class bitset<N> and initializes it with *this.
22 Returns: x.flip().
```

```
bitset<N>& flip() noexcept;
23 Effects: Toggles all bits in *this.
24 Returns: *this.
```

```
bitset<N>& flip(size_t pos);
25 Throws: out_of_range if pos does not correspond to a valid bit position.
26 Effects: Toggles the bit at position pos in *this.
27 Returns: *this.
```

```
unsigned long to_ulong() const;
28 Throws: overflow_error if the integral value x corresponding to the bits in *this cannot be represented as type unsigned long.
29 Returns: x.
```

```
unsigned long long to_ullong() const;
30 Throws: overflow_error if the integral value x corresponding to the bits in *this cannot be represented as type unsigned long long.
31 Returns: x.
```

```
template<class charT = char,
class traits = char_traits<charT>,
class Allocator = allocator<charT>>
basic_string<charT, traits, Allocator>
to_string(charT zero = charT('0'), charT one = charT('1')) const;
32 Effects: Constructs a string object of the appropriate type and initializes it to a string of length N characters. Each character is determined by the value of its corresponding bit position in *this. Character position N - 1 corresponds to bit position zero. Subsequent decreasing character positions correspond to increasing bit positions. Bit value zero becomes the character zero, bit value one becomes the character one.
33 Returns: The created object.
```

```
size_t count() const noexcept;
34 Returns: A count of the number of bits set in *this.
```