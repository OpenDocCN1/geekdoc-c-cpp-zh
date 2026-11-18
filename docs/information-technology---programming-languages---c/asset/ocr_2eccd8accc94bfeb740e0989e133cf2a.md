Effects: Sets all bits in *this.
Returns: *this.

```
bitset<N>& set(size_t pos, bool val = true);
```

Requires: pos is valid
Throws: out_of_range if pos does not correspond to a valid bit position.
Effects: Stores a new value in the bit at position pos in *this. If val is nonzero, the stored value is one, otherwise it is zero.
Returns: *this.

```
bitset<N>& reset() noexcept;
```

Effects: Resets all bits in *this.
Returns: *this.

```
bitset<N>& reset(size_t pos);
```

Requires: pos is valid
Throws: out_of_range if pos does not correspond to a valid bit position.
Effects: Resets the bit at position pos in *this.
Returns: *this.

```
bitset<N>& operator*() const noexcept;
```

Effects: Constructs an object x of class bitset<N> and initializes it with *this.
Returns: x.flip().

```
bitset<N>& flip() noexcept;
```

Effects: Toggles all bits in *this.
Returns: *this.

```
bitset<N>& flip(size_t pos);
```

Requires: pos is valid
Throws: out_of_range if pos does not correspond to a valid bit position.
Effects: Toggles the bit at position pos in *this.
Returns: *this.

```
unsigned long to_ulong() const;
```

Throws: overflow_error if the integral value x corresponding to the bits in *this cannot be represented as type unsigned long.
Returns: x.

```
unsigned long long to_ullong() const;
```

Throws: overflow_error if the integral value x corresponding to the bits in *this cannot be represented as type unsigned long long.

# § 20.5.2