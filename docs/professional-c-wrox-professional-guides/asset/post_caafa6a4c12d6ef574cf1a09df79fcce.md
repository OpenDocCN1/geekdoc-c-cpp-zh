
```cpp
// Defer the details to the increment() helper.
template<typename Key, typename T, typename Compare, typename Hash>
HashIterator<Key, T, Compare, Hash>&
HashIterator<Key, T, Compare, Hash>::operator++()
{
    increment();
    return *this;
}
```

```cpp
// Defer the details to the increment() helper.
template<typename Key, typename T, typename Compare, typename Hash>
const HashIterator<Key, T, Compare, Hash>
HashIterator<Key, T, Compare, Hash>::operator++(int)
{
    auto oldit = *this;
    increment();
    return oldit;
}
```

```cpp
// Defer the details to the decrement() helper.
template<typename Key, typename T, typename Compare, typename Hash>
HashIterator<Key, T, Compare, Hash>&
HashIterator<Key, T, Compare, Hash>::operator--()
{
    decrement();
    return *this;
}
```

```cpp
// Defer the details to the decrement() helper.
template<typename Key, typename T, typename Compare, typename Hash>
const HashIterator<Key, T, Compare, Hash>
HashIterator<Key, T, Compare, Hash>::operator--(int)
{
    auto oldit = *this;
    decrement();
    return oldit;
}
```

Code snippet from Hashmap/FinalHashmap/hashmap.cpp

Incrementing a HashIterator tells it to refer to the “next” element in the container. This method first increments the list iterator, then checks if it has reached the end of its bucket. If so, it finds the next non-empty bucket in the hashmap and sets the list iterator equal to the start element in that bucket. Note that it can’t simply move to the next bucket, because there might not be any elements in it. If there are no more empty buckets, mit is set, by the convention chosen for this example, to the end iterator of the last bucket in the hashmap, which is the special “end” position of the HashIterator. Iterators are not required to be any safer than dumb pointers, so error-checking for things like incrementing an iterator already at the end is not required:

```cpp
// Behavior is undefined if mit already refers to the past-the-end element in the table, or is already invalid.
template<typename Key, typename T, typename Compare, typename Hash>
void HashIterator<Key, T, Compare, Hash>::increment()
{
    // mit is an iterator into a single bucket. Increment it.
    ++mit;
    // If we're at the end of the current bucket,
    // find the next bucket with elements.
    if (mit == (*mHashmap->mElems)[mBucket].end()) {
        for (size_t i = mBucket + 1; i < (*mHashmap->mElems).size(); i++) {
            if (((*mHashmap->mElems)[i].empty())) {
                // We found an empty bucket.
                // Make mit refer to the first element in it.
                mit = (*mHashmap->mElems)[i].begin();
                mBucket = i;
                return;
            }
        }
        // No more empty buckets. Assign mit to refer to the end
        // iterator of the last list.
        mBucket = (*mHashmap->mElems).size() - 1;
        mit = (*mHashmap->mElems)[mBucket].end();
    }
}
```

Code snippet from HashMap/FinalHashMap/Hashmap.cpp

Decrement is the inverse of increment: It makes the iterator refer to the “previous” element in the container. However, there is an asymmetry because of the asymmetry between the way the start and end positions are represented: Start is the first element, but end is “one past” the last element. The algorithm for decrement checks first if the underlying list iterator is at the start of its current bucket. If not, it can just be decremented. Otherwise, the code needs to check for the first nonempty bucket before the current one. If one is found, the list iterator must be set to refer to the last element in the bucket, which is the end iterator decremented by one. If no non-empty buckets are found, the decrement is invalid, so the code can do anything (behavior is undefined):

![](img/54b594caaf7430c479dc1b5dd490a4e6_655_0.png)

```cpp
// Behavior is undefined if mit already refers to the first element
// in the table, or is otherwise invalid.
template<typename Key, typename T, typename Compare, typename Hash>
void HashIterator<Key, T, Compare, Hash>::decrement() {
    // mit is an iterator into a single bucket.
    // If it’s at the beginning of the current bucket, don’t decrement it.
    // Instead, try to find a non-empty bucket ahead of the current one.
    if (mit == (*mHashmap->mElems)[mBucket].begin()) {
        for (size_t i = mBucket - 1; i >= 0; --i) {
            if (((*mHashmap->mElems)[i].empty())) {
                mit = (*mHashmap->mElems)[i].end();
                --mit;
                mBucket = i;
                return;
            }
        }
    }
    // No more non-empty buckets. This is an invalid decrement.
    // Assign mit to refer to one before the start element of the first
    // list (an invalid position).
    mit = (*mHashmap->mElems)[0].begin();
    --mit;
    mBucket = 0;
} else {
    // We're not at the beginning of the bucket, so just move down.
    --mit;
}
}
```

Code snippet from Hashmap/FinalHashmap/hashmap.cpp

Note that both increment() and decrement() access protected members of the hashmap class. Thus, the hashmap class must declare HashIterator to be a friend class.

After increment() and decrement(), operator== and operator!= are positively simple. They just compare each of the three data members of the objects:

```cpp
template<typename Key, typename T, typename Compare, typename Hash>
bool HashIterator<Key, T, Compare, Hash>::operator==(
    const HashIterator& rhs) const
{
    // All fields, including the hashmap to which the iterators refer,
    // must be equal.
    return (mHashmap == rhs.mHashmap && mBucket == rhs.mBucket &&
        mit == rhs.mit);
}
```

```cpp
template<typename Key, typename T, typename Compare, typename Hash>
bool HashIterator<Key, T, Compare, Hash>::operator!=(
    const HashIterator& rhs) const
{
    return !(*this == rhs);
}
```

Code snippet from Hashmap/FinalHashmap/hashmap.cpp

## const Iterators

Technically, you should provide both an iterator and a const iterator for your hashmap class. The const iterator should function like the iterator, but should provide read-only access to the elements. The iterator should always be convertible to a const iterator. We omit the details of the const iterator and leave its implementation as an exercise for the reader.

## Iterator typedefs and Access Methods

The final piece involved in providing iterator support for the hashmap is to supply the necessary typedefs in the hashmap class definition and to write the begin() and end() methods and the C++11 cbegin() and cend() methods on the hashmap. The typedefs and method prototypes look like this:

```cpp
template <typename Key, typename T, typename Compare = std::equal_to<Key>,
    typename Hash = DefaultHashKey>
class hashmap
{
    public:
    // Other typedefs omitted for brevity
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_656_0.png)

![](img/54b594caaf7430c479dc1b5dd490a4e6_656_1.png)

```cpp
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

```cpp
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

```cpp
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
