```
protected:
 size_t mNumBuckets;
 });
```

Code snippet from Hashmap/BasicHashmap/hashmap_b

```
// Throws invalid_argument if numBuckets is illegal
 DefaultHashStrings::DefaultHash(size_t numBuckets) throw (invalid_argument)
 {
 if (numBuckets <= 0) {
 throw invalid_argument("numBuckets must be > 0");
 }
 }
 mNumBuckets = numBuckets;
 }
 // Uses the division method for hashing after summing the
 // ASCII values of all the characters in key.
 size_t DefaultHashStrings::hash(const string& key) const
 {
 size_t sum = 0;
 for (size_t i = 0; i < key.size(); i++) {
 sum += (unsigned char)key[i];
 }
 return (sum % mNumBuckets);
 }
```

Code snippet from Hashmap/BasicHashmap/hashmap.cpp

If the client wants to use other pointer types or objects as the key, she should write her own hash class for those types.

> The hash functions shown in this section are examples for the basic hashmap implementation. They do not guarantee uniform hashing for all key universes. If you need more mathematically rigorous hash functions, or if you don’t know what “uniform hashing” is, consult an algorithms reference from Appendix B.

# The Hashmap Interface

A hashmap supports three basic operations: insertion, deletion, and lookup. Of course, it provides a constructor, destructor, copy constructor, and copy assignment operator as well. With C++11 it should also support a move constructor and move assignment operator. Here is the public portion of the hashmap class template:

```
template <typename Key, typename T, typename Compare = std::equal_to<Key>,
 typename Hash = DefaultHash<Key>>
 class hashmap
 {
 public:
 typedef Key key_type;
 typedef T mapped_type;
```