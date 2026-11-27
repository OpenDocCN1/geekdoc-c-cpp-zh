```
**21.3.3.5 operator>** [string.op>]

template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT, traits, Allocator>& lhs,
               const basic_string<charT, traits, Allocator>& rhs) noexcept;

1 Returns: lhs.compare(rhs) > 0.

template<class charT, class traits, class Allocator>
bool operator>(const charT* lhs,
               const basic_string<charT, traits, Allocator>& rhs);

2 Returns: rhs.compare(lhs) < 0.

template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT, traits, Allocator>& lhs,
               const charT* rhs);

3 Returns: lhs.compare(rhs) > 0.
```

```
**21.3.3.6 operator<=** [string.op<=]

template<class charT, class traits, class Allocator>
bool operator<=(const basic_string<charT, traits, Allocator>& lhs,
                const basic_string<charT, traits, Allocator>& rhs) noexcept;

1 Returns: lhs.compare(rhs) <= 0.

template<class charT, class traits, class Allocator>
bool operator<=(const charT* lhs,
                const basic_string<charT, traits, Allocator>& rhs);

2 Returns: rhs.compare(lhs) >= 0.

template<class charT, class traits, class Allocator>
bool operator<=(const basic_string<charT, traits, Allocator>& lhs,
                const charT* rhs);

3 Returns: lhs.compare(rhs) <= 0.
```

```
**21.3.3.7 operator>=** [string.op>=]

template<class charT, class traits, class Allocator>
bool operator>=(const basic_string<charT, traits, Allocator>& lhs,
                const basic_string<charT, traits, Allocator>& rhs) noexcept;

1 Returns: lhs.compare(rhs) >= 0.

template<class charT, class traits, class Allocator>
bool operator>=(const charT* lhs,
                const basic_string<charT, traits, Allocator>& rhs);

2 Returns: rhs.compare(lhs) <= 0.

template<class charT, class traits, class Allocator>
bool operator>=(const basic_string<charT, traits, Allocator>& lhs,
                const charT* rhs);

3 Returns: lhs.compare(rhs) >= 0.
```

```
**21.3.3.8 swap** [string.special]

template<class charT, class traits, class Allocator>
```