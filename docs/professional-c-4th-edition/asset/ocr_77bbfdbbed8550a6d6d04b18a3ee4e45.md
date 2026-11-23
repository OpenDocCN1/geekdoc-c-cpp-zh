# Iterator Type Aliases and Access Methods

The final piece involved in providing iterator support for hash_map is to supply the necessary type aliases in the hash_map class template, and to write the begin(), end(), cbegin(), and cend() methods. The type aliases and method prototypes look like this:

```
template <typename Key, typename T, typename KeyEqual = std::equal_to<>, 
typename Hash = hashKey>
class hash_map
{
public:
    // Other type aliases omitted for brevity
    using iterator = hash_map_iterator<hash_map_type>;
    using const_iterator = const_hash_map_iterator<hash_map_type>;

    // Iterator methods
    iterator begin();
    iterator end();
    const_iterator begin() const;
    const_iterator end() const;
    const_iterator cbegin() const;
    const_iterator cend() const;

    // Remainder of class definition omitted for brevity
};
```

The implementation of begin() includes an optimization for the case when there are no elements in the hash_map, in which case the end iterator is returned. Here is the code:

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::iterator
hash_map<Key, T, KeyEqual, Hash>::begin()
{
    if (mSize == 0) {
        // Special case: there are no elements, so return the end iterator.
        return end();
    }

    // We know there is at least one element. Find the first element.
    for (size_t i = 0; i < mBuckets.size(); ++i) {
        if (!mBuckets[i].empty()) {
            return hash_map_iterator<hash_map_type<i,
                                      std::begin(mBuckets[i]), this>;
        }
    }

    // Should never reach here, but if we do, return the end iterator.
    return end();
}
```

end() creates a hash_map_iterator referring to the end iterator of the last bucket:

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::iterator
hash_map<Key, T, KeyEqual, Hash>::end()
{
    // The end iterator is the end iterator of the list of the last bucket.
    size_t bucket = mBuckets.size() - 1;
```