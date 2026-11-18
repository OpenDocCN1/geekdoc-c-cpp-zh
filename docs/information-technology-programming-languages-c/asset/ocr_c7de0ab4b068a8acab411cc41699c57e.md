```
```cpp
const sub_match<Biliter>& rhs);
Returns:
rhs.compare(typename sub_match<Biliter>::string_type(lhs.data(), lhs.size())) == 0
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator!=
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& lhs,
const sub_match<Biliter>& rhs);
Returns: (!lhs == rhs).
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator<
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& lhs,
const sub_match<Biliter>& rhs);
Returns:
rhs.compare(typename sub_match<Biliter>::string_type(lhs.data(), lhs.size())) > 0
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator>()
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& lhs,
const sub_match<Biliter>& rhs);
Returns: rhs < lhs.
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator<=
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& lhs,
const sub_match<Biliter>& rhs);
Returns: !(lhs < rhs).
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator>=
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& lhs,
const sub_match<Biliter>& rhs);
Returns: !(rhs < lhs).
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator==
const sub_match<Biliter>& lhs,
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& rhs);
Returns:
lhs.compare(typename sub_match<Biliter>::string_type(rhs.data(), rhs.size())) == 0
```
```

```
```cpp
template <class BidIter, class ST, class SA>
bool operator!=
const sub_match<Biliter>& lhs,
const basic_string<typename iterator_traits<BidIter>::value_type, ST, SA>& rhs);
Returns: !(lhs == rhs).
```
```