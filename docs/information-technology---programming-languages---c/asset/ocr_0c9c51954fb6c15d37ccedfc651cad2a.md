Returns: lhs + basic_string<charT,traits,Allocator>(rhs).
Remarks: Uses traits::length().

```
template<class charT, class traits, class Allocator>
basic_string<charT,traits,Allocator>
operator+(basic_string<charT,traits,Allocator>&& lhs,
          const charT* rhs);
```

Returns: std::move(lhs.append(rhs)).
Remarks: Uses traits::length().

```
template<class charT, class traits, class Allocator>
basic_string<charT,traits,Allocator>
operator+(const basic_string<charT,traits,Allocator>&& lhs,
          charT rhs);
```

Returns: lhs + basic_string<charT,traits,Allocator>(1,rhs).

```
template<class charT, class traits, class Allocator>
basic_string<charT,traits,Allocator>
operator+(basic_string<charT,traits,Allocator>&& lhs,
          charT rhs);
```

Returns: std::move(lhs.append(1, rhs)).

# 21.4.8.2 operator== [string::operator==]

```
template<class charT, class traits, class Allocator>
bool operator==(const basic_string<charT,traits,Allocator>& lhs,
                const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

Returns: lhs.compare(rhs) == 0.

```
template<class charT, class traits, class Allocator>
bool operator==(const charT* lhs,
                const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

Returns: rhs == lhs.

```
template<class charT, class traits, class Allocator>
bool operator==(const basic_string<charT,traits,Allocator>& lhs,
                const charT* rhs) noexcept;
```

Requires: rhs points to an array of at least traits::length(rhs) + 1 elements of charT.
Returns: lhs.compare(rhs) == 0.

# 21.4.8.3 operator!= [string::op!=]

```
template<class charT, class traits, class Allocator>
bool operator!=(const basic_string<charT,traits,Allocator>& lhs,
                const basic_string<charT,traits,Allocator>& rhs) noexcept;
```

Returns: ! (lhs == rhs).

```
template<class charT, class traits, class Allocator>
bool operator!=(const charT* lhs,
```

§ 21.4.8.3