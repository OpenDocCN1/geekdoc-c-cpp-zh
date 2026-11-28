# 10.1 The Concept of Function Objects

```
if (beg == end) {
    return beg;
}
else {
    ForwIter next = beg;
    return remove_copy_if(++next, end, beg, op);
}
```

The algorithm uses find_if() to find the first element that should be removed. However, the algorithm then uses a copy of the passed predicate op to process the remaining elements, if any. Here, It in its original state is used again and also removes the third element of the remaining elements, which is in fact the sixth element.

This behavior is not a bug. The standard does not specify how often a predicate might be copied internally by an algorithm. Thus, to get the guaranteed behavior of the C++ standard library, you should not pass a function object for which the behavior depends on how often it is copied or called. Thus, if you call a unary predicate for two arguments and both arguments are equal, the predicate should always yield the same result.

In other words: A predicate should always be stateless. That is, a predicate should not change its state due to a call, and a copy of a predicate should have the same state as the original. To ensure that you can't change the state of a predicate due to a function call, you should declare operator() as a constant member function.

It is possible to avoid this surprising behavior and to guarantee that this algorithm works as expected even for a function object such as It in without any performance penalties. You could implement remove_if() in such a way that the call of find_if() is replaced by its contents:

```
template <typename ForwIter, typename Predicate>
ForwIter std::remove_if(ForwIter beg, ForwIter end,
                        Predicate op)
{
    while (beg != end && !op(*beg)) {
        ++beg;
    }
    if (beg == end) {
        return beg;
    }
    else {
        ForwIter next = beg;
        return remove_copy_if(++next, end, beg, op);
    }
}
```

So, it might be a good idea to change the implementation of remove_if() or submit a change request to the implementer of the library. To my knowledge, this problem arises in current implementations only with the remove_if() algorithm. If you use remove_copy_if(), all works as expected. (Whether the C++ standard library should guarantee the expected behavior in cases such