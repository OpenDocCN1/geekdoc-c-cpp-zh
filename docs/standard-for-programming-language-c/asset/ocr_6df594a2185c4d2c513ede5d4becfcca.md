bitset<>& operator<<=(size_t pos) noexcept;

Effects: Replaces each bit at position I in *this with a value determined as follows:
— If I < pos, the new value is zero;
— If I >= pos, the new value is the previous value of the bit at position I - pos.

Returns: *this.

bitset<>& operator>>=(size_t pos) noexcept;

Effects: Replaces each bit at position I in *this with a value determined as follows:
— If I >= N - I, the new value is zero;
— If I < N - I, the new value is the previous value of the bit at position I + pos.

Returns: *this.

bitset<>& set() noexcept;

Effects: Sets all bits in *this.

Returns: *this.

bitset<>& set(size_t pos, bool val = true);

Throws: out_of_range if pos does not correspond to a valid bit position.

Effects: Stores a new value in the bit at position pos in *this. If val is nonzero, the stored value is one, otherwise it is zero.

Returns: *this.

bitset<>& reset() noexcept;

Effects: Resets all bits in *this.

Returns: *this.

bitset<>& reset(size_t pos);

Throws: out_of_range if pos does not correspond to a valid bit position.

Effects: Resets the bit at position pos in *this.

Returns: *this.

bitset<N>() operator-() const noexcept;

Effects: Constructs an object x of class bitset<N> and initializes it with *this.

Returns: x.flip().

bitset<>& flip() noexcept;

Effects: Toggles all bits in *this.

Returns: *this.

bitset<>& flip(size_t pos);

Throws: out_of_range if pos does not correspond to a valid bit position.

Effects: Toggles the bit at position pos in *this.

Returns: *this.

unsigned long to_ulong() const;