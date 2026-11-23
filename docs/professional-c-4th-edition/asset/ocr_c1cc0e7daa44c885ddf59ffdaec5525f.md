```
```cpp
// Use the findElement() helper, and C++17 structured bindings.
auto[it, bucket] = findElement(k);
if (it == std::end(buckets[bucket])) {
    // Element not found -- return the end iterator.
    return end();
}
// Return found -- convert the bucket/iterator to a hash_map_iterator.
return hash_map_iterator<hash_map_type>(bucket, it, this);
}
```
```

The const version of find() returns a const_hash_map_iterator. It uses const_cast to call the non-const version of find() to avoid code duplication. Note that the non-const find() returns a hash_map_iterator, which is convertible to a const_hash_map_iterator.

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::const_iterator
hash_map<Key, T, KeyEqual, Hash>::find(const key_type& k) const
{
    return const_cast<hash_map_type*>(this)->find(k);
}
```
```

The implementations of both versions of equal_range() are identical, except that one returns a pair of hash_map_iterators while the other returns a pair of const_hash_map_iterators. They both simply forward the request to find(). A hash_map cannot have elements with duplicate keys, so the result of equal_range() for hash_map is always a pair of identical iterators.

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
std::pair<
    typename hash_map<Key, T, KeyEqual, Hash>::iterator,
    typename hash_map<Key, T, KeyEqual, Hash>::iterator>
hash_map<Key, T, KeyEqual, Hash>::equal_range(const key_type& k)
{
    auto it = find(k);
    return std::make_pair(it, it);
}
```
```

Because hash_map does not allow duplicate keys, count() can only return 1 or 0 if it finds the element, and 0 if it doesn't. The implementation just wraps a call to find(). The find() method returns the end iterator if it can't find the element. count() retrieves an end iterator by calling end() in order to compare it.

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::size_type
hash_map<Key, T, KeyEqual, Hash>::count(const key_type& k) const
{
    // There are either 1 or 0 elements matching key k.
    // If we can find a match, return 1, otherwise return 0.
    if (find(k) == end()) {
        return 0;
    } else {
        return 1;
    }
}
```
```