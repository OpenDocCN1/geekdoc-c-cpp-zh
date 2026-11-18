35 Returns: !(lhs < rhs).
template <class Biter>
bool operator<(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

36 Returns: !(rhs < lhs).
template <class Biter>
bool operator==(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

37 Returns: lhs.compare(typename sub_match<Biter>::string_type(1, rhs)) == 0.
template <class Biter>
bool operator!=(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

38 Returns: !(lhs == rhs).
template <class Biter>
bool operator<(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

39 Returns: lhs.compare(typename sub_match<Biter>::string_type(1, rhs)) < 0.
template <class Biter>
bool operator>(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

40 Returns: rhs < lhs.
template <class Biter>
bool operator>=(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

41 Returns: !(lhs < rhs).
template <class Biter>
bool operator<=(const sub_match<Biter>& lhs,
const typename iterator_traits<Biter>::value_type& rhs);

42 Returns: !(rhs < lhs).
template <class charT, class ST, class Biter>
basic_ostream<charT, ST>&
operator<<(basic_ostream<charT, ST>& os, const sub_match<Biter>& m);

43 Returns: os << m.str();

# 31.10 Class template match_results [re.results]

1 Class template match_results denotes a collection of character sequences representing the result of a regular expression match. Storage for the collection is allocated and freed as necessary by the member functions of class template match_results.

2 The class template match_results satisfies the requirements of an allocator-aware container and of a sequence container (26.2.1, 26.2.3) except that only operations defined for const-qualified sequence containers are supported and that the semantics of comparison functions are different from those required for a container.

3 A default-constructed match_results object has no fully established result state. A match result is ready when, as a consequence of a completed regular expression match modifying such an object, its result state