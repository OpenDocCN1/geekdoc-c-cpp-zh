# 31.4.3 Associative Containers

Associative containers provide lookup based on keys. They come in two variants:

+   - Ordered associative containers do lookup based on an ordering criterion, by default < (less than). They are implemented as balanced binary trees, usually red-black trees.
+   - Unordered associative containers do lookup based on a hash function. They are implemented as hash tables with linked overflow.

Both came as

+   - maps: sequences of {key,value} pairs
+   - sets: maps without values (or you could say that the key is also the value)

Finally, maps and sets, whether ordered or unordered, come in two variants:

+   - "Plain" sets or maps with a unique entry for each key
+   - "Multi" sets or maps for which multiple entries can exist for each key

The name of an associative container indicates its place in this 3-dimensional space: {set|map, plain|unordered, ordered|multiset|multimap}. "Plain" is never spelled out, so the associative containers are:

| set | multiset | unordered_set | unordered_multiset |
|---|---|---|---|
| map | multimap | unordered_map | unordered_multimap |

Their template arguments are described in §31.4.

Internally, a map and an unordered_map are very different. See §31.2.1 for graphical representations. In particular, map uses its comparison criterion (typically <) on a key to search through a balanced tree (an O(log(n)) operation), whereas unordered_map applies a hash function on a key to find a slot in a hash table (an O(1) operation for a good hash function).

# 31.4.3.1 Ordered Associative Containers

Here are the template arguments and member types for map:

```
template<typename Key,
    typename T,
    typename Compare = allocator-pair<const Key, T>>>
class map (
public:
    using key_type = Key;
    using mapped_type = T;
    using value_type = pair<const Key, T>;
    using key_compare = Compare;
    using allocator_type = Allocator;
    using reference = value_type&;
    using const_reference = const value_type&;
    using iterator = /* implementation-defined */';
    using const_iterator = /* implementation-defined */';
    using size_type = /* implementation-defined */';
    using difference_type = /* implementation-defined */';
```