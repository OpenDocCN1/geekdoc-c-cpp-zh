Note that the C++ standard specifies the *interface*, but not the *implementation*, of each container and algorithm. Thus, different vendors are free to provide different implementations. However, the standard also specifies performance requirements as part of the interface, which the implementations must meet.

This section provides an overview of the various containers available in the STL.

# vector

A *vector* stores a sequence of elements and provides random access to these elements. You can think of a *vector* as an array of elements that grows dynamically as you insert elements and provides some bounds checking. Like an array, the elements of a *vector* are stored in contiguous memory.

> A *vector* in C++ is a synonym for a dynamic array: an array that grows and shrinks automatically in response to the number of elements it stores.

*vectors* provide fast element insertion and deletion (amortized constant time) at the end of the *vector*. Amortized constant time insertion means that most of the time insertions are done in constant time O(1). However, sometimes the *vector* needs to grow in size to accommodate new elements which have a complexity of O(N). On average this results in O(1) complexity or amortized constant time. Details are explained in Chapter 12. A *vector* has slow (linear time) insertion and deletion anywhere else, because the operation must move all the elements “down” or “up” by one to make room for the new element or to fill the space left by the deleted element. Like arrays, *vectors* provide fast (constant time) access to any of their elements.

You should use a *vector* in your programs when you need fast access to the elements, but do not plan to add or remove elements often. A good rule of thumb is to use a *vector* whenever you would have used an array. For example, a system-monitoring tool might keep a list of computer systems that it monitors in a *vector*. Only rarely would new computers be added to the list, or current computers removed from the list. However, users would often want to look up information about a particular computer, so lookup times should be fast.

> Use a *vector* instead of an array whenever possible.

There is a template specialization available for *vector<bool>* to store Boolean values in a *vector*. This specialization optimizes space allocation for the Boolean elements; however, the standard does not specify how an implementation of *vector<bool>* should optimize space. The difference between the *vector<bool>* specialization and the *bitset* discussed further in this chapter is that the *bitset* container is of fixed size.

# list

An STL *list* is a *doubly linked list* structure. Like an array or *vector*, it stores a sequence of elements. However, unlike an array or *vector*, the elements of a *list* are not necessarily in