```
operator<<(basic_ostream<charT, ST>& os, const sub_match<BiIter>& m);

43 Returns: (os << m.str());
```

# 28.10 Class template match_results

Class template match_results denotes a collection of character sequences representing the result of a regular expression match. Storage for the collection is allocated and freed as necessary by the member functions of class template match_results.

The class template match_results shall satisfy the requirements of an allocator-aware container and of a sequence container, as specified in 23.2.3, except that only operations defined for const-qualified sequence containers are supported.

A default-constructed match_results object has no fully established result state. A match result is ready when, as a consequence of a completed regular expression match modifying such an object, its result state becomes fully established. The effects of calling most member functions from a match_results object that is not ready are undefined.

The sub_match object stored at index 0 represents sub-expression 0, i.e., the whole match. In this case the sub_match member matched is always true. The sub_match object stored at index n denotes what matched the marked sub-expression n within the matched regular expression. If the sub-expression n participated in a regular expression match then the sub_match member matched evaluates to true, and members first and second denote the range of characters [first,second) which formed that match. Otherwise matched is false, and members first and second point to the end of the sequence that was searched. [Note: The sub_match objects representing different sub-expressions that did not participate in a regular expression match need not be distinct. — end note]

```
namespace std {
  template <class BidirectionalIterator,
            class Allocator = allocator<sub_match<BidirectionalIterator> > >
  class match_results {
  public:
    typedef sub_match<BidirectionalIterator>        value_type;
    typedef const value_type&                       const_reference;
    typedef const_reference                         reference;
    typedef implementation-defined                  const_iterator;
    typedef const_iterator                          iterator;
    typedef typename
      iterator_traits<BidirectionalIterator>::difference_type
                                                    difference_type;
    typedef typename allocator_traits<Allocator>::size_type
                                                    size_type;
    typedef typename iterator_traits<BidirectionalIterator>::
                                                    allocator_type;
    typedef value_type                              char_type;
    typedef basic_string<char_type>                 string_type;

    // 28.10.1, construct/copy/destroy:
    explicit match_results(const Allocator& a = Allocator());
    match_results(const match_results& m);
    match_results(match_results&& m) noexcept;
    match_results& operator=(const match_results& m);
    match_results& operator=(match_results&& m);
    ~match_results();

    // 28.10.2, state:
```