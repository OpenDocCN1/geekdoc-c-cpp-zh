...
elements:
P
i
e
t
ptg10564057

What is common for all iterators is their semantics and the naming of their operations. For example, applying ++ to any iterator yields an iterator that refers to the next element. Similarly, * yields the element to which the iterator refers. In fact, any object that obeys a few simple rules like these is an iterator (§33.1.4). Furthermore, users rarely need to know the type of a specific iterator; each container “knows” its iterator types and makes them available under the conventional names iterator and const_iterator. For example, list<Entr y>::iterator is the general iterator type for list<Entr y>.

We rarely have to worry about the details of how that type is defined.

# 4.5.3 Stream Iterators

Iterators are a general and useful concept for dealing with sequences of elements in containers.

However, containers are not the only place where we find sequences of elements. For example, an input stream produces a sequence of values, and we write a sequence of values to an output stream.

Consequently, the notion of iterators can be usefully applied to input and output.