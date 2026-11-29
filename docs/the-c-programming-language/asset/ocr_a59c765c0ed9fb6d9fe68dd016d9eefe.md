| Iterator Operations (§iso.24.4.4) | |
|---|---|
| `advance(p)` | Like `p+=n`; `p` must be at least an input iterator |
| `x-distance(p,q)` | Like `q-p`; `p` must be at least an input iterator |
| `q=next(p,n)` | Like `q=p+n`; `p` must be at least a forward iterator |
| `q=next(p)` | `q=next(p,1)` |
| `q=prev(p,n)` | Like `q=p-n`; `p` must be at least a bidirectional iterator |
| `q=prev(p)` | `q=prev(p,1)` |

In each case, if `p` is not a random-access iterator, the algorithm will take `n` steps.

# ## 33.2 Iterator Adapters

In `<iterator>`, the standard library provides adaptors to generate useful related iterator types from a given iterator type:

| Iterator Adaptors | | |
|---|---|---|
| `reverse_iterator` | Iterator backward | §33.2.1 |
| `back_insert_iterator` | Insert at end | §33.2.2 |
| `front_insert_iterator` | Insert at beginning | §33.2.2 |
| `insert_iterator` | Insert anywhere | §33.2.2 |
| `move_iterator` | Move rather than copy | §33.2.3 |
| `raw_storage_iterator` | Write to uninitialized storage | §34.6.2 |

Iterators for `istream`s are described in §38.5.

# ### 33.2.1 Reverse Iterator

Using an iterator we can traverse a sequence `[b:e)` from `b` to `e`. If the sequence allows bidirectional access, we can also traverse the sequence in reverse order, from `e` to `b`. An iterator that does that is called a `reverse_iterator`. A `reverse_iterator` iterates from the end of the sequence defined by its underlying iterator to the beginning of that sequence. To get a half-open sequence, we must consider `b-1` as one past the end and `e-1` as the start of the sequence: `[e-1:b-1)`. Thus, the fundamental relation between a reverse iterator and its corresponding iterator is `&*(reverse_iterator(p))==&(p-1)`. In particular, if `v` is a `vector`, `v.rbegin()` points to its last element, `v[v.size()-1]`. Consider:

![](bbox=[0.154, 0.802, 0.8, 0.878])

This sequence can be viewed like this using a `reverse_iterator`: