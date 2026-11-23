Note that the DefaultHash class is templatized on the key type that it hashes, in order to support a templatized hashmap container. The implementation of the constructor is trivial:

```
```cpp
// Throws invalid_argument if numBuckets is illegal
template <typename T>
DefaultHash<T>::DefaultHash(size_t numBuckets) throw (invalid_argument)
{
    if (numBuckets <= 0) {
        throw invalid_argument("numBuckets must be > 0");
    }
    mNumBuckets = numBuckets;
}
```
```

The implementation of hash() is trickier, partially because it must apply to keys of any type. It is supposed to map the key to one of the mNumBuckets buckets. The following hash() function first computes an integer-sized hash value, then limits the calculated hash value to the number of hash buckets by taking the modulo of the calculated value:

```
```cpp
// Uses the division method for hashing.
// Treats the key as a sequence of bytes, sums the ASCII
// values of the bytes, and mods the total by the number
// of buckets.
template <typename T>
size_t DefaultHash<T>::hash(const T& key) const
{
    size_t bytes = sizeof(key);
    size_t res = 0;
    for (size_t i = 0; i < bytes; ++i) {
        unsigned char b = *((unsigned char*)&key + i);
        res += b;
    }
    return (res % mNumBuckets);
}
```
```

Unfortunately, when using the preceding method on strings, the function will calculate the hash of the entire string object, and not just of the actual text. The result is that two string objects with the same text will generate different hash values, because some fields of the string objects will be different. Therefore, it’s a good idea to provide a specialization of the DefaultHash class for strings. Template specialization is discussed in detail in Chapter 19.

```
```cpp
// Specialization for strings
template <>
class DefaultHash<string>
{
public:
    // Throws invalid_argument if numBuckets is illegal
    DefaultHash(size_t numBuckets = 101) throw (invalid_argument);
    size_t hash(const string& key) const;
    size_t numbuckets() const ( return mNumBuckets; )
}
```
```