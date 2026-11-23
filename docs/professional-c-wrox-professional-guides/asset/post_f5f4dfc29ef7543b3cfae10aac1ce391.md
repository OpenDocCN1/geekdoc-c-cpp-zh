
The first decision to make about your iterator is what kind it will be: forward, bidirectional, or random access. Random access iterators don't make much sense for associative containers, so bidirectional seems like the logical choice for the hashmap iterator. That means you must also provide operator++, operator--, operator==, and operator!=. Consult Chapter 12 for more details on the requirements for the different iterators.

The second decision is how to order the elements of your container. The hashmap is unsorted, so iterating in a sorted order is probably too difficult. Instead, your iterator can just step through the buckets, starting with the elements in the first bucket and progressing to those in the last bucket. This order will appear random to the client, but will be consistent and repeatable.

The third decision is how to represent your iterator internally. The implementation is usually quite dependent on the internal implementation of the container. The first purpose of an iterator is to refer to a single element in the container. In the case of the hashmap, each element is in an STL list, so perhaps the hashmap iterator can be a wrapper around a list iterator referring to the element in question. However, the second purpose of a bidirectional iterator is to allow the client to progress to the next or previous element from the current. In order to progress from one bucket to the next, you need to track also the current bucket and the hashmap object to which the iterator refers.

Once you've chosen your implementation, you must decide on a consistent representation for the end iterator. Recall that the end iterator should really be the "past-the-end" marker: the iterator that's reached by applying ++ to an iterator referring to the final element in the container. The hashmap iterator can use as its end iterator the end iterator of the list of the final bucket in the hashmap.

## The HashIterator Class

Given the decisions made in the previous section, it's time to define the HashIterator class. The first thing to note is that each HashIterator object is an iterator for a specific instantiation of the hashmap class. In order to provide this one-to-one mapping, the HashIterator must also be a class template on the same parameters as the hashmap class.

The main question in the class definition is how to conform to the bidirectional iterator requirements. Recall that anything that behaves like an iterator is an iterator. Your class is not required to subclass another class in order to qualify as a bidirectional iterator. However, if you want your iterator to be usable in the generic algorithms functions, you must specify its traits. The discussion on writing STL algorithms earlier in this chapter explains that iterator_traits is a class template that defines five typedefs for each iterator type. It can be partially specialized for your new iterator type just if you want. Alternatively, the default implementation of the iterator_traits class template just grabs the five typedefs out of the iterator class itself. Thus, you can define those typedefs directly in your iterator class. In fact, C++ makes it even easier than that. Instead of defining them yourself, you can just subclass the iterator class template, which provides the typedefs for you. That way you only need to specify the iterator type and the element type as template arguments to the iterator class template. The HashIterator is a bidirectional iterator, so you can specify bidirectional_iterator_tag as the iterator type. Other legal iterator types are input_iterator_tag, output_iterator_tag, forward_iterator_tag, and random_access_iterator_tag. For the HashIterator, the element type is pair<const Key, T>.

Basically, it all boils down to the fact that you should subclass your iterator classes from the generic iterator class template.

![](img/54b594caaf7430c479dc1b5dd490a4e6_652_0.png)

```
// HashIterator class definition
template<typename Key, typename T, typename Compare, typename Hash>
class HashIterator : public std::iterator<std::bidirectional_iterator_tag,
pair<const Key, T>>
{
public:
    HashIterator(); // Bidirectional iterators must supply default ctor
    HashIterator(size_t bucket,
                 typename list<pair<const Key, T>>::iterator listIt,
                 const hashmap<Key, T, Compare, Hash>* inHashmap);
    pair<const Key, T>& operator*() const;
    // Returns a pointer to something to which -> can be applied.
    // Return type points to a pair<const Key, T>, to which the compiler will
    // apply -> again.
    pair<const Key, T>* operator->() const;
    HashIterator<Key, T, Compare, Hash>& operator++();
    const HashIterator<Key, T, Compare, Hash> operator++(int);
    HashIterator<Key, T, Compare, Hash>& operator--();
    const HashIterator<Key, T, Compare, Hash> operator--(int);
    bool operator==(const HashIterator<Key, T, Compare, Hash>& rhs) const;
    bool operator!=(const HashIterator<Key, T, Compare, Hash>& rhs) const;
    // Don't need to define what we want
    // default behavior is what we want
    // Don't need destructor because the default behavior
    // (not deleting mHashmap) is what we want.
    // The following are ok as member functions because we don't
    // support comparisons of different types to this one.
    bool operator==(const HashIterator& rhs) const;
    bool operator!=(const HashIterator& rhs) const;
protected:
    size_t mBucket;
    typename list<pair<const Key, T>>::iterator mIt;
    const hashmap<Key, T, Compare, Hash>* mHashmap;
    // Helper methods for operator++ and operator--
    void increment();
    void decrement();
};
```

> Code snippet from Hashmap/FinalHashmap/hashmap.h

If the definitions and implementations (shown in the next section) of the overloaded operators confuse you, consult Chapter 18 for details on operator overloading.

## The HashIterator Method Implementations

The HashIterator constructors initialize the three member variables. The default constructor exists only so that clients can declare HashIterator variables without initializing them. An iterator constructed with the default constructor does not need to refer to any value, and attempting any operations on it is allowed to have undefined results:

![](img/54b594caaf7430c479dc1b5dd490a4e6_653_0.png)

// Dereferencing or incrementing an iterator constructed with the
// default ctor is undefined, so it doesn't matter what values we give
// here.
template<typename Key, typename T, typename Compare, typename Hash>
HashIterator<Key, T, Compare, Hash>::HashIterator()
{
    mBucket = 0;
    mIt = list<pair<const Key, T>>::iterator();
    mHashmap = nullptr;
}
template<typename Key, typename T, typename Compare, typename Hash>
HashIterator<Key, T, Compare, Hash>::HashIterator(
    size_t bucket, typename list<pair<const Key, T>>::iterator listIt,
    const hashmap<Key, T, Compare, Hash>* inHashmap) :
    mBucket(bucket), mIt(listIt), mHashmap(inHashmap)
{
}

Code snippet from HashMap/FinalHashMap/hashmap.cpp

The implementations of the dereferencing operators are concise, but can be tricky. Chapter 18 explains that operator* and operator-> are asymmetric; operator* returns the actual underlying value, which in this case is the element to which the iterator refers, while operator-> must return something to which the arrow operator can be applied to the iterator. Thus, it returns a pointer to the element. The compiler then applies -> to the pointer, which will result in accessing a field of the element:

![](img/54b594caaf7430c479dc1b5dd490a4e6_653_1.png)

// Return the actual element
template<typename Key, typename T, typename Compare, typename Hash>
pair<const Key, T>& HashIterator<Key, T, Compare, Hash>::operator*() const
{
    return *mIt;
}
// Return the iterator, so the compiler can apply -> to it to access
// the actual desired field.
template<typename Key, typename T, typename Compare, typename Hash>
pair<const Key, T>*
HashIterator<Key, T, Compare, Hash>::operator->() const
{
    return &(*mIt);
}

Code snippet from HashMap/FinalHashMap/hashmap.cpp

The increment and decrement operators are implemented as follows, which defer the actual incrementing and decrementing procedures to the increment() and decrement() helper methods:
