2 A multiset satisfies all of the requirements of a container, of a reversible container (23.2), of an associative container (23.2.6), and of an allocator-aware container (Table 86). multiset also provides most operations described in 23.2.6 for duplicate keys. This means that a multiset supports the a_eq operations in 23.2.6 but not the a_uniq operations. For a multiset<Key> both the key_type and value_type are Key. Descriptions are provided here only for operations on multiset that are not described in one of these tables and for operations where there is additional semantic information.

```
namespace std {
template <class Key, class Compare = default_order_t<Key>,
          class Allocator = allocator<Key>>
class multiset {
public:
// types:
using key_type        = Key;
using key_compare     = Compare;
using value_type      = Key;
using value_compare   = Compare;
using allocator_type  = Allocator;
using pointer         = typename allocator_traits<Allocator>::pointer;
using const_pointer   = typename allocator_traits<Allocator>::const_pointer;
using reference       = value_type&;
using const_reference = const value_type&;
using size_type       = implementation-defined; // see 23.2
using difference_type = implementation-defined; // see 23.2
using iterator        = implementation-defined; // see 23.2
using const_iterator  = std::reverse_iterator<iterator>;
using reverse_iterator = std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
using node_type       = unspecified;

// 23.4.7.2, construct/copy/destroy
multiset() : multiset(Compare()) { }
explicit multiset(const Compare& comp, const Allocator& = Allocator());
template <class InputIterator>
  multiset(InputIterator first, InputIterator last,
           const Compare& comp = Compare(), const Allocator& = Allocator());
multiset(const multiset& x);
multiset(multiset&& x);
explicit multiset(const Allocator&);
multiset(const multiset&, const Allocator&);
multiset(multiset&&, const Allocator&);
multiset(initializer_list<value_type>, const Compare& = Compare(),
         const Allocator& = Allocator());
template <class InputIterator>
  multiset(InputIterator first, InputIterator last, const Allocator& a)
    : multiset(first, last, Compare(), a) { }
multiset(initializer_list<value_type> il, const Allocator& a)
  : multiset(il, Compare(), a) { }
~multiset();
multiset& operator=(const multiset& x);
multiset& operator=(multiset&& x)
  noexcept(allocator_traits<Allocator>::is_always_equal::value &&
           is_nothrow_move_assignable_v<Compare>);
multiset& operator=(initializer_list<value_type>);
allocator_type get_allocator() const noexcept;
```