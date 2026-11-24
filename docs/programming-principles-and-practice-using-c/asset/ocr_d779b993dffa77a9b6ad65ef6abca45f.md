We again left a serious error in that program. Find it, fix it, and suggest a general remedy for that kind of problem.

# 20.4 Linked lists

Consider again the graphical representation of the notion of a sequence:

![](bbox=[0.25, 0.29, 0.72, 0.37])

Compare it to the way we visualize a vector in memory:

![](bbox=[0.28, 0.42, 0.71, 0.48])

Basically, the subscript 0 identifies the same element as does the iterator v.begin(), and the subscript v.size() identifies the one-beyond-the-last element also identified by the iterator v.end().

The elements of the vector are consecutive in memory. That's not required by STL's notion of a sequence, and it so happens that there are many algorithms where we would like to insert an element in between two existing elements without moving those existing elements. The graphical representation of the abstract notion suggests the possibility of inserting elements (and of deleting elements) without moving other elements. The STL notion of iterators supports that.

The data structure most directly suggested by the STL sequence diagram is called a linked list. The arrows in the abstract model are usually implemented as pointers. An element of a linked list is part of a “link” consisting of the element and one or more pointers. A linked list where a link has just one pointer (to the next link) is called a singly-linked list and a where a link has pointers to both the previous link and the next link is called a doubly-linked list. We will sketch the implementation of a doubly-linked list, which is what the C++ standard library provides under the name of list. Graphically, it can be represented like this:

![](bbox=[0.25, 0.85, 0.72, 0.93])