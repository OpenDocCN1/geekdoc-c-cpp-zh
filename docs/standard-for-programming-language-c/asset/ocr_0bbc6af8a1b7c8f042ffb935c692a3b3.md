```
template <class charT, class traits, size_t N>
    basic_ostream<charT, traits>&
    operator<<(basic_ostream<charT, traits>& os, const bitset<N>& x);
}
```

1 The header <bitset> defines a class template and several related functions for representing and manipulating fixed-size sequences of bits.

# 20.9.2 Class template bitset [template.bitset]

```
namespace std {
template<size_t N> class bitset {
    public:
    // bit reference:
    class reference {
        friend class bitset;
        reference() noexcept;
    public:
        ~reference() noexcept;
        reference& operator=(bool x) noexcept;       // for b[j] = x;
        reference& operator=(const reference&) noexcept; // for b[i] = b[j];
        bool operator~() const noexcept;             // flips the bit
        operator bool() const noexcept;              // for x = b[i];
        reference& flip() noexcept;                  // for b[i].flip();
    };

    // 20.9.2.1 constructors
    constexpr bitset() noexcept;
    constexpr bitset(unsigned long long val) noexcept;
    template<class charT, class traits, class Allocator>
      explicit bitset(
        const basic_string<charT, traits, Allocator>& str,
        typename basic_string<charT, traits, Allocator>::size_type pos = 0,
        typename basic_string<charT, traits, Allocator>::size_type n =
          basic_string<charT, traits, Allocator>::npos,
        charT zero = charT('0'), charT one = charT('1'));
    template<class charT>
      explicit bitset(
        const charT* str,
        typename basic_string<charT>::size_type n = basic_string<charT>::npos,
        charT zero = charT('0'),
        charT one = charT('1'));

    // 20.9.2.2 bitset operations
    bitset<N>& operator=(const bitset<N>& rhs) noexcept;
    bitset<N>& operator=(const bitset<N>&& rhs) noexcept;
    bitset<N>& operator=(const bitset<N>&& rhs) noexcept;
    bitset<N>& operator&=(const bitset<N>& rhs) noexcept;
    bitset<N>& operator&=(size_t pos) noexcept;
    bitset<N>& operator&=(bool val) noexcept;
    bitset<N>& set() noexcept;
    bitset<N>& set(size_t pos, bool val = true);
    bitset<N>& reset() noexcept;
    bitset<N>& reset(size_t pos);
    bitset<N>& operator~() const noexcept;
    bitset<N>& flip() noexcept;
    bitset<N>& flip(size_t pos);
}
```