bool bitset<bits>::any () const

- Returns whether any bit is set.

bool bitset<bits>::none () const

- Returns whether no bit is set.

bool bitset<bits>::test (size_t idx) const

- Returns whether the bit at position idx is set.
- Throws out_of_range if idx >= size().

bool bitset<bits>::operator== (const bitset<bits>& bits) const

- Returns whether all bits of *this and bits have the same value.

bool bitset<bits>::operator!= (const bitset<bits>& bits) const

- Returns whether any bits of *this and bits have a different value.

# Manipulating Operations

bitset<bits>& bitset<bits>::set ()

- Sets all bits to true.
- Returns the modified bitset.

bitset<bits>& bitset<bits>::set (size_t idx)

- Sets the bit at position idx to true.
- Returns the modified bitset.
- Throws out_of_range if idx >= size().

bitset<bits>& bitset<bits>::set (size_t idx, bool value)

- Sets the bit at position idx according to value.
- Returns the modified bitset.
- Throws out_of_range if idx >= size().
- Before C++11, type value had type int so that 0 set the bit to false, and any value other than 0 set it to true.

bitset<bits>& bitset<bits>::reset ()

- Resets all bits to false (assigns 0 to all bits).
- Returns the modified bitset.