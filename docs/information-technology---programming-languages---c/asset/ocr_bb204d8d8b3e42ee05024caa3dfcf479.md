```
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

+   2 Returns: rhs != lhs.

```
template<class charT, class traits, class Allocator>
bool operator!=(const basic_string<charT,traits,Allocator>& lhs,
const charT* rhs) noexcept;
```

+   3 Requires: rhs points to an array of at least traits::length(rhs) + 1 elements of charT.

+   4 Returns: lhs.compare(rhs) != 0.

# 21.4.8.4 operator< [string::op<]

```
template<class charT, class traits, class Allocator>
bool operator<(const basic_string<charT,traits,Allocator>& lhs,
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

+   1 Returns: lhs.compare(rhs) < 0.

```
template<class charT, class traits, class Allocator>
bool operator<(const charT* lhs,
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

+   2 Returns: rhs.compare(lhs) > 0.

```
template<class charT, class traits, class Allocator>
bool operator<(const basic_string<charT,traits,Allocator>& lhs,
const charT* rhs) noexcept;
```

+   3 Returns: lhs.compare(rhs) < 0.

# 21.4.8.5 operator> [string::op>]

```
template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT,traits,Allocator>& lhs,
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

+   1 Returns: lhs.compare(rhs) > 0.

```
template<class charT, class traits, class Allocator>
bool operator>(const charT* lhs,
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

+   2 Returns: rhs.compare(lhs) < 0.

```
template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT,traits,Allocator>& lhs,
const charT* rhs) noexcept;
```

+   3 Returns: lhs.compare(rhs) > 0.

# 21.4.8.6 operator<= [string::op<=]

```
template<class charT, class traits, class Allocator>
bool operator<=(const basic_string<charT,traits,Allocator>& lhs,
const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

§ 21.4.8.6