```
cout << x << ", ";
}
```

The visible difference is that iteration through a **map** is ordered and for an **unordered_map** it is not: unordered: {andy,7}, {al,9}, {bill,-3}, {barbara,12},

**ordered**: {al,9}, {andy, 7}, {barbara,12}, {bill,-3},

Iteration over an **unordered_map** depends on the order of insertion, the hash function, and the load factor. In particular, there is no guarantee that elements are printed in the order of their insertion.

# 31.4.3.3 Constructing unordered_maps

The **unordered_map** has a lot of template arguments and member type aliases to match: template<typename Key,

```
typename T,

typename Hash = hash<Key>,

typename Pred = std::equal_to<Key>,

typename Allocator = std::allocator<std::pair<const Key, T>>> class unordered_map {

public:

using key_type = Key;

using value_type = std::pair<const Key, T>;

using mapped_type = T;

using hasher = Hash;
```