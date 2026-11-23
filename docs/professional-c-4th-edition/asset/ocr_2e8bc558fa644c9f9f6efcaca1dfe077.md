# Unordered Associative Container Type Alias Requirements

Unordered associative containers require the following type aliases.

| TYPE NAME | DESCRIPTION |
| :--- | :--- |
| key_type | The key type with which the container is instantiated |
| mapped_type | The element type with which the container is instantiated |
| value_type | pair<const Key, T> |
| hasher | The hash type with which the container is instantiated |
| key_equal | The equality predicate with which the container is instantiated |
| local_iterator | An iterator type to iterate through a single bucket. Cannot be used to iterate across buckets. |
| const_local_iterator | A const iterator type to iterate through a single bucket. Cannot be used to iterate across buckets. |
| node_type | A type to represent a node. See Chapter 17 for a discussion on nodes. Not further discussed in this section. |

Here is the hash_map definition with an updated set of type aliases. Note that the definition of ListType has been moved, because the definitions of the local aliases require ListType.

```
template <typename Key, typename T, typename KeyEqual = std::equal_to<>, 
          typename Hash = hash<Key>>
class hash_map
{
public:
    using key_type = Key;
    using mapped_type = T;
    using value_type = std::pair<const Key, T>;
    using hasher = Hash;
    using key_equal = KeyEqual;
    using reference = value_type&;
    using const_reference = const value_type&;
    using size_type = size_t;
    using difference_type = ptrdiff_t;
    using hash_map_type = hash_map<Key, T, KeyEqual, Hash>;
    using iterator = hash_map_iterator<hash_map_type>;
    using const_iterator = const hash_map_iterator<hash_map_type>;

private:
    using ListType = std::list<value_type>;

public:
    using local_iterator = typename ListType::iterator;
    using const_local_iterator = typename ListType::const_iterator;
}; // Remainder of hash_map class definition omitted for brevity
```