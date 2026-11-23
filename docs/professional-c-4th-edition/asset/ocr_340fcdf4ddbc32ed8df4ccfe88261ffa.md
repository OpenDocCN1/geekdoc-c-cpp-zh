# Removing All Elements

clear() simply clears each bucket, and sets the size of the hash_map to zero:

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
void hash_map<Key, T, KeyEqual, Hash>::clear() noexcept
{
    // Call clear on each bucket.
    for (auto& bucket : m_buckets) {
        bucket.clear();
    }

    mSize = 0;
}
```

# Swapping

The swap() method just swaps all data members using std::swap():

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
void hash_map<Key, T, KeyEqual, Hash>::swap(
    hash_map<Key, T, KeyEqual, Hash>& other) noexcept
{
    using std::swap;

    swap(mBuckets, other.mBuckets);
    swap(mSize, other.mSize);
    swap(mEqual, other.mEqual);
    swap(mHash, other.mHash);
}
```

The following standalone swap() function is also provided, which simply forwards to the swap() method:

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
void swap(hash_map<Key, T, KeyEqual, Hash>& first,
    hash_map<Key, T, KeyEqual, Hash>& second) noexcept
{
    first.swap(second);
}
```

# Assignment Operators

Here are the implementations of the copy and move assignment operators. See Chapter 9 for a dis-
cussion of the copy-and-swap idiom.

```
template <typename Key, typename T, typename KeyEqual, typename Hash>
hash_map<Key, T, KeyEqual, Hash>&
hash_map<Key, T, KeyEqual, Hash>::operator=(
    const hash_map<Key, T, KeyEqual, Hash>& rhs)
{
    // check for self-assignment
    if (this == &rhs) {
        return *this;
    }
}
```