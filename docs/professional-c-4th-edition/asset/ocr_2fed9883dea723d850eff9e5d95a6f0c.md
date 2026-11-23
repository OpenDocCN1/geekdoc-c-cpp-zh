```
```cpp
bool inserted = false;
if (it == std::end(mBuckets[bucket])) {
    // We didn't find the element, so insert a new one.
    it = mBuckets[bucket].insert(it, x);
    inserted = true;
    mSize++;
}
return std::make_pair(
    hash_map_iterator<hash_map_type>(bucket, it, this), inserted);
}
```
```

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::iterator
hash_map<Key, T, KeyEqual, Hash>::insert(
    const_iterator /*hint*/, const value_type& x)
{
    // Completely ignore position.
    return insert(x).first;
}
```
```

The third form of insert() is a method template for the same reason as the constructor shown earlier: it should be able to insert elements by using iterators from containers of any type. The actual implementation uses an insert_iterator, described earlier in this chapter.

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
template <typename InputIterator>
void hash_map<Key, T, KeyEqual, Hash>::insert(
    InputIterator first, InputIterator last)
{
    // Copy each element in the range by using an insert_iterator adaptor.
    // Give begin() as a dummy position -- insert ignores it anyway.
    std::insert_iterator<hash_map_type> inserter(*this, begin());
    std::copy(first, last, inserter);
}
```
```

The last insert operation accepts an initializer list. The implementation for hash_map simply forwards the work to the insert() method accepting an iterator range:

```
```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
void hash_map<Key, T, KeyEqual, Hash>::insert(
    std::initializer_list<value_type> il)
{
    insert(std::begin(il), std::end(il));
}
```
```

With this insert() method, you can write code as follows:

```
```cpp
myHash.insert({
    {"KeyFour", 400 },
    {"KeyFive", 500 } });
```
```