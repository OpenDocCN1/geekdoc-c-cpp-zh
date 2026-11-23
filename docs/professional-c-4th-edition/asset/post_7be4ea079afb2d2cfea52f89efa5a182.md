
the previous version of the hash_map. This implementation also adds a type alias hash_map_type to give a shorter name to a specific template instantiation of hash_map:

```
template <typename Key, typename T, typename KeyEqual = std::equal_to<>, typename Hash = hash<Key>> class hash_map { public: using key_type = Key; using mapped_type = T; using value_type = std::pair<const Key, T>; using reference = value_type&; using const_reference = const value_type&; using size_type = size_t; using difference_type = ptrdiff_t; using hash_map_type = hash_map<Key, T, KeyEqual, Hash>; }; // Remainder of class definition omitted for brevity
```

## Required Methods

| METHOD | DESCRIPTION | WORST-CASE COMPLEXITY |
|---|---|---|
| Default constructor | Constructs an empty container | Constant |
| Copy constructor | Performs a deep copy of the container | Linear |
| Move constructor | Performs a move constructing operation | Constant |
| Copy assignment operator | Performs a deep copy of the container | Linear |
| Move assignment operator | Performs a move assignment operation | Constant |
| Destructor | Destroys dynamically allocated memory; this method calls destructor on all elements left in the container | Linear |
| iterator begin(); const_iterator begin() const; | Returns an iterator referring to the first element in the container | Constant |
| iterator end(); const_iterator end() const; | Returns an iterator referring to one-past-the-last element in the container | Constant |
| const_iterator cbegin() const; | Returns a const iterator referring to the first element in the container | Constant |
| `const_iterator cend() const;` | Returns a const iterator referring to one-past-the-last element in the container | Constant |
| `operator== operator!=` | Comparison operators that compare two containers, element by element | Linear |
| `void swap(Container&) noexcept;` | Swaps the contents of the container passed to the method with the object on which the method is called | Constant |
| `size_type size() const;` | Returns the number of elements in the container | Constant |
| `size_type max_size() const;` | Returns the maximum number of elements the container can hold | Constant |
| `bool empty() const;` | Returns whether the container has any elements | Constant |

> NOTE In this hash_map example, comparison operators are omitted. Implementing them would be a good exercise for you to try, but you first have to think about the semantics of equality for two hash_maps. One possibility could be that two hash_maps are equal if and only if they have exactly the same number of buckets with the same contents. Similarly, you'll have to think about what it means for a hash_map to be less than another hash_map. An option is to define it as a pairwise comparison of the elements.

The following code snippet shows the declarations of the remaining methods except for begin(), end(), cbegin(), and cend(). Those are covered in the next section.

```cpp
template <typename Key, typename T, typename KeyEqual = std::equal_to<>,
          typename Hash = hash<Key>>
class hash_map {
public:
// Type aliases omitted for brevity

// Size methods
bool empty() const;
size_type size() const;
size_type max_size() const;
}; // Other methods omitted for brevity
```

The implementations of size() and empty() are easy because the hash_map implementation tracks its size in the mSize data member. Note that size_type is one of the type aliases defined in the class. Because it is a member of the class, such a return type in the implementation must be fully qualified with typename hash_map<Key, T, KeyEqual, Hash>::

```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
bool hash_map<Key, T, KeyEqual, Hash>::empty() const
{
    return mSize == 0;
}

template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::size_type
hash_map<Key, T, KeyEqual, Hash>::size() const
{
    return mSize;
}
```

max_size() is a little trickier. At first, you might think the maximum size of a hash_map container is the sum of the maximum size of all the lists. However, the worst-case scenario is that all the elements hash to the same bucket. Thus, the maximum size it can claim to support is the maximum size of a single list:

```cpp
template <typename Key, typename T, typename KeyEqual, typename Hash>
typename hash_map<Key, T, KeyEqual, Hash>::size_type
hash_map<Key, T, KeyEqual, Hash>::max_size() const
{
    return mBuckets[0].max_size();
}
```

## Writing an Iterator

The most important container requirement is the iterator. In order to work with the generic algorithms, every container must provide an iterator for accessing the elements in the container. Your iterator should generally provide overloaded operator* and operator->, plus some other operations depending on its specific behavior. As long as your iterator provides the basic iterator operations, everything should be fine.

The first decision to make about your iterator is what kind it will be: forward, bidirectional, or random access. Random-access iterators don't make much sense for associative containers, so bidirectional seems like the logical choice for a hash_map iterator. That means you must also provide operator++, operator--, operator+=, and operator-=. Consult Chapter 17 for more details on the requirements for the different iterators.

The second decision is how to order the elements of your container. The hash_map is unsorted, so iterating in a sorted order is probably too difficult. Instead, your iterator can just step through the buckets, starting with the elements in the first bucket and progressing to those in the last bucket. This order will appear random to the client, but will be consistent and repeatable.

The third decision is how to represent your iterator internally. The implementation is usually quite dependent on the internal implementation of the container. The first purpose of an iterator is to refer to a single element in the container. In the case of a hash_map, each element is in a Standard Library list, so perhaps a hash_map iterator can be a wrapper around a list iterator referring to the element in question. However, the second purpose of a bidirectional iterator is to allow the client to progress to the next or previous element from the current one. In order to progress from one bucket to the next, you need to track the current bucket and the hash_map object to which the iterator refers.

Once you've chosen your implementation, you must decide on a consistent representation for the end iterator. Recall that the end iterator should really be the “past-the-end” marker: the iterator that’s reached by applying ++ to an iterator referring to the final element in the container. A hash_map iterator can use as its end iterator the end iterator of the list of the final bucket in the hash_map.

A container needs to provide both a const iterator and a non-const iterator. The non-const iterator must be convertible to a const iterator. This implementation defines a const_hash_map_iterator class with hash_map_iterator deriving from it.

## The const_hash_map_iterator Class

Given the decisions made in the previous section, it’s time to define the const_hash_map_iterator class. The first thing to note is that each const_hash_map_iterator object is an iterator for a specific instantiation of the hash_map class. In order to provide this one-to-one mapping, the const_hash_map_iterator must also be a class template with the hash map type as a template parameter called HashMap.

The main question in the class definition is how to conform to the bidirectional iterator requirements. Recall that anything that behaves like an iterator is an iterator. Your class is not required to derive from another class in order to qualify as a bidirectional iterator. However, if you want your iterator to be usable in the generic algorithms functions, you must specify its traits. The discussion earlier in this chapter explains that iterator_traits is a class template that defines, for each iterator type, five type aliases: value_type, difference_type, iterator_category, pointer, and reference. The iterator_traits class template could be partially specialized for your new iterator type if you want. Alternatively, the default implementation of the iterator_traits class template just grabs the five type aliases out of the iterator class itself. Thus, you can simply define those type aliases directly in your iterator class. The const_hash_map_iterator is a bidirectional iterator, so you specify bidirectional_iterator_tag as the iterator category. Other legal iterator categories are input_iterator_tag, output_iterator_tag, forward_iterator_tag, and random_access_iterator_tag. For the const_hash_map_iterator, the element type is typename HashMap::value_type.

Here is the basic const_hash_map_iterator class definition:

```cpp
template <typename HashMap>
class const_hash_map_iterator
{
    public:
        using value_type = typename HashMap::value_type;
        using difference_type = ptrdiff_t;
        using iterator_category = std::bidirectional_iterator_tag;
        using pointer = value_type*;
        using reference = value_type&;
        using list_iterator_type = typename HashMap::ListType::const_iterator;
```
