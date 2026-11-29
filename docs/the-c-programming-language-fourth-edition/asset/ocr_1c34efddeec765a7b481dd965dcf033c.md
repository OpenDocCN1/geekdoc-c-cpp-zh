Given these helpers, advance() can consistently use the optimal algorithm:

```
template<typename Iter>
void advance(Iter p, int n)
// use the optimal algorithm
{
advance_helper(p,n,typename iterator_traits<Iter>::iterator_category{});
}
```

Typically, advance() and/or advance_helper() will be inlined to ensure that no run-time overhead is introduced by this tag dispatch technique. Variants of this technique are pervasive in the STL.

The key properties of an iterator are described by the aliases in iterator_traits: template<typename Iter>

```
struct iterator_traits {
ptg10564057
using value_type = typename Iter::value_type;
using difference_type = typename Iter::difference_type;
using pointer = typename Iter::pointer;
// pointer type
using reference = typename Iter::reference;
// reference type
using iterator_category = typename Iter::iterator_category; // (tag)
```