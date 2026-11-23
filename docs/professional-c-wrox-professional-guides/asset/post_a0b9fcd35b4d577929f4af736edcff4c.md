
There are five template parameters: the key type, the value type, the hash type, the equal comparison type, and the allocator type. With the last three parameters you can define your own hash function, equal comparison function, and allocator function, respectively. These parameters can usually be ignored since they have default values. We recommend you keep those default values.

For example, it's not trivial to implement your own good hash function. The most important parameters are the first two. As with maps, C++11 uniform initialization can be used to initialize the unordered_map with elements as shown in the following example:

```
unordered_map<int, string> m = {
    {1, "Item 1"},
    {2, "Item 2"},
    {3, "Item 3"},
    {4, "Item 4"}
};
for (auto& p : m)
    cout << p.first << " = " << p.second << endl;
```

Code snippet from unordered_map/unordered_map.cpp

The following table summarizes the differences between a map and an unordered_map.

| OPERATION | map | unordered_map |
|---|---|---|
| at() | x | x |
| begin() | x | x |
| bucket() | | x |
| bucket_count() | | x |
| bucket_size() | | x |
| cbegin() | x | x |
| cend() | x | x |
| clear() | x | x |
| count() | x | x |
| crbegin() | x | |
| crend() | x | |
| emplace() | x | x |
| emplace_hint() | x | x |
| empty() | x | x |
| end() | x | x |
| equal_range() | x | x |
| erase() | x | x |
| find() | x | x |
| insert() | x | x |
| iterator / const_iterator | x | x |
| load_factor() | | x |
| local_iterator / const_local_iterator | | x |
| lower_bound() | x | |
| max_bucket_count() | | x |
| max_load_factor() | | x |
| operator[] | x | x |
| rbegin() | x | |
| rehash() | | x |
| rend() | x | |
| reserve() | | x |
| reverse_iterator / const_reverse_iterator | x | |
| size() | x | x |
| swap() | x | x |
| upper_bound() | x | |

As with a normal map, all keys in an unordered_map should be unique. The preceding table includes a number of hash specific methods. For example, load_factor() returns the average number of elements per bucket to give you an indication on the number of collisions. The bucket_count() method returns the number of buckets in the container. It also provides a local_iterator and const_local_iterator allowing you to iterate over the elements in a single bucket, but these may not be used to iterate across buckets. The bucket(key) method returns the index of the bucket that contains the given key; begin(n) returns a local_iterator referring to the first element in the bucket with index n, and end(n) returns a local_iterator referring to one-past-the-last element in the bucket with index n. The example in the next section will make things more clear on how to use these methods.

## unordered_map Example: Phone Book

The following example uses an unordered_map to represent a phone book. The name of a person will be the key while the phone number will be the value associated with that key.

```
template<class T>
void printMap(const T& m)
{
    for (auto& p : m) {
        cout << p.first << " (Phone: " << p.second << ")" << endl;
    }
    cout << "-------" << endl;
}

int main()
{
    // Create a hash table.
    unordered_map<string, string> um;
    um.insert(
        {
            {"Marc G.", "123-456789"},
            {"Zulija N.", "987-654321"},
            {"Scott K.", "654-987321"}
        });
    printMap(um);
    // Add/remove some phone numbers.
    um.insert(make_pair("John D.", "+31-987654"));
    um["Johan G."] = "963-258147";
    um["Freddy K."] = "999-256256";
    um.erase("Freddy K.");
    printMap(um);
    // Find the bucket index for a specific key.
    int bucket = um.bucket("Marc G.");
    cout << "Marc G. is in bucket " << bucket
         << " which contains the following "
         << um.bucket_size(bucket) << " elements." << endl;
    // Get begin and end iterators for the elements in this bucket.
    // "auto" is used here. The compiler will derive the type
    // of both iterators as
    // unordered_map<string, string>::const_local_iterator
    auto liter = um.cbegin(bucket);
    auto literEnd = um.cend(bucket);
    while (liter != literEnd) {
        cout << *liter << " --> " << *liter++ << endl;
    }
    cout << "-------" << endl;
    // Print some statistics about the hash table
    cout << "There are " << um.bucket_count() << " buckets." << endl;
    cout << "Average number of elements in a bucket is "
         << um.load_factor() << endl;
    return 0;
}
```

This example uses a lot of C++11 features: unordered_map, range-based for loop, auto and initializer_lists. The output of this code is as follows:

```
Zulija N. (Phone: 987-654321)
Marc G. (Phone: 123-456789)
Scott K. (Phone: 654-987321)
----------------------------------------
John D. (Phone: +31-987654)
Zulija N. (Phone: 987-654321)
Marc G. (Phone: 123-456789)
Marc G. (Phone: 932-456789)
Scott K. (Phone: 654-987321)
----------------------------------------
Marc G. is in bucket 4 which contains the following 1 elements:
Marc G. (Phone: 123-456789)
----------------------------------------
There are 11 buckets.
Average number of elements in a bucket is 0.454545
```

## unordered_multimap

The unordered_multimap is an unordered_map that allows multiple elements with the same key. Their interfaces are almost identical, with the following changes:

- unordered_multimaps do not provide operator[]. The semantics of this operator does not make sense if there can be multiple elements with a single key.
- Inserts on unordered_multimaps always succeed. Thus, the unordered_multimap insert() method that adds a single element returns only an iterator.

![](img/54b594caaf7430c479dc1b5dd490a4e6_480_0.png)

As discussed earlier with multimaps, looking up elements in unordered_multimaps cannot be done using operator[] because it is not provided. You can use find() but it will return an iterator referring to any one of the elements with a given key (not necessarily the first element with that key). Instead, it's best to use the equal_range() method, which will return a pair of iterators: one referring to the first element matching a given key and one referring to one-past-the-last element matching a given key. The use of equal_range() is exactly the same as discussed in the context of the multimap, so you can refer the example given for multimaps to see how it works.

## unordered_set/unordered_multiset

The <unordered_set> header file defines the unordered_set and unordered_multiset which are very similar to the set and multiset respectively; except that they do not sort their keys and that they use a hash function. The differences between the unordered_set and the unordered_map are similar to the differences between the set and the map as discussed earlier in this chapter, so they are not discussed in details here. The Standard Library Reference resource on the website contains a thorough summary of the unordered_set and unordered_multiset operations.

## OTHER CONTAINERS

There are several other parts of the C++ language that work with the STL to varying degrees, including standard C-style arrays, strings, streams, and the bitset.

## Standard C-Style Arrays

Recall that “dumb” pointers are bona fide iterators because they support the required operators. This point is more than just a piece of trivia. It means that you can treat standard C-style arrays as STL containers by using pointers to their elements as iterators. Standard C-style arrays, of course, don’t provide methods like size(), empty(), insert(), and erase(), so they aren’t true STL containers. Nevertheless, because they do support iterators through pointers, you can use them in the algorithms described in Chapter 13 and in some of the methods described in this chapter.

For example, you could copy all the elements of a standard C-style array into a vector using the insert() method of a vector that takes an iterator range from any container. This insert() method prototype looks like this:

```
template <class InputIterator> iterator insert(const_iterator position,
   InputIterator first, InputIterator last);
```

If you want to use a standard C-style int array as the source, then the templatized type of InputIterator becomes int*. Here is the full example:

![](img/54b594caaf7430c479dc1b5dd490a4e6_481_0.png)

```
int arr[10]; // standard C-style array
vector<int> vec; // STL vector

// Initialize each element of the array to the value of its index.
for (int i = 0; i < 10; i++) {
   arr[i] = i;
}

// Insert the contents of the array into the end of the vector.
vec.insert(vec.end(), arr, arr + 10);

// Print the contents of the vector.
for (auto i : vec) {
   cout << i << " ";
}
```

Note that the iterator referring to the first element of the array is the address of the first element, which is arr in this case. The name of an array alone is interpreted as the address of the first element. The iterator referring to the end must be one-past-the-last element, so it’s the address of the first element plus 10, or arr+10.
