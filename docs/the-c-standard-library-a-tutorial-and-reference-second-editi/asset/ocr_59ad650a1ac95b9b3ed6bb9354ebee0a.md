```
namespace std {
template <typename T>
struct iterator_traits<T*> {
    typedef T           value_type;
    typedef ptrdiff_t   difference_type;
    typedef random_access_iterator_tag iterator_category;
    typedef T*          pointer;
    typedef T&          reference;
};
}
```

Thus, for any type "pointer to T," it is defined as having the random-access iterator category. A corresponding partial specialization exists for constant pointers (const T*).

Note that output iterators can be used only to write something. Thus, in the case of an output iterator, value_type, difference_type, pointer, and reference may be defined as void.

# 9.5.1 Writing Generic Functions for Iterators

Using iterator traits, you can write generic functions that derive type definitions or use different implementation code depending on the iterator category.

# Using Iterator Types

A simple example of the use of iterator traits is an algorithm that needs a temporary variable for the elements. Such a temporary value is declared simply like this:

```
typename std::iterator_traits<T>::value_type tmp;
```

where T is the type of the iterator.

Another example is an algorithm that shifts elements cyclically:

```
template <typename ForwardIterator>
void shift_left (ForwardIterator beg, ForwardIterator end)
{
    // temporary variable for first element
    typedef typename
    std::iterator_traits<ForwardIterator>::value_type value_type;

    if (beg == end) {
        // save value of first element
        value_type tmp(*beg);
        // shift following values
        ...
    }
}
```