```
typedef HashIterator<Key, T, Compare, Hash> iterator;
typedef HashIterator<Key, T, Compare, Hash> const_iterator;
// Iterator methods
iterator begin();
iterator end();
const_iterator begin() const;
const_iterator end() const;
const_iterator cbegin() const; // For C++11
const_iterator cend() const; // For C++11
// Remainder of class definition omitted for brevity
};
```

Code snippet from Hashmap/FinalHashmap/hashmap.h

The trickiest aspect of begin() is to remember to return the end iterator if there are no elements in the container:

```
template <typename Key, typename T, typename Compare, typename Hash>
typename hashmap<Key, T, Compare, Hash>::iterator
hashmap<Key, T, Compare, Hash>::begin()
{
    if (size == 0) {
        // Special case: there are no elements, so return the end iterator
        return end();
    }

    // We know there is at least one element. Find the first element.
    for (size_t i = 0; i < mElems->size(); ++i) {
        if (((*mElems)[i]).empty()) {
            return HashIterator<Key, T, Compare, Hash>(i,
                (*mElems)[i].begin(), this);
        }
    }

    // Should never reach here, but if we do, return the end iterator
    return end();
}
```

Code snippet from Hashmap/FinalHashmap/hashmap.cpp

end() creates a HashIterator referring to the end iterator of the last bucket:

```
template <typename Key, typename T, typename Compare, typename Hash>
typename hashmap<Key, T, Compare, Hash>::iterator
hashmap<Key, T, Compare, Hash>::end()
{
    // The end iterator is just the end iterator of the list in last bucket.
    return HashIterator<Key, T, Compare, Hash>(mElems->size() - 1,
        (*mElems)[mElems->size() - 1].end(), this);
}
```

Code snippet from Hashmap/FinalHashmap/hashmap.cpp