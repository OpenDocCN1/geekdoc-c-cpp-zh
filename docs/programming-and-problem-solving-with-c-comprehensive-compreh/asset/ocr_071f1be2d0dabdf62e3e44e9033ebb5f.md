Now, suppose instead that you could just write `cout << phonebook["Sylva Jones"]` to look up the number. That is, suppose you could find the phone number just by referring to its associated value.

Computer scientists refer to this kind of lookup as access by association, **associative lookup**, or **content addressable access**. The value that is used for searching is called the key, and collectively these values must be ordered in a manner that allows two keys to be compared. In many cases, the keys must also be unique. Associative lookup is the basis for many kinds of database processing as well as having a wide variety of other uses.

> Associative lookup (content-addressable access) The process of retrieving a value based on an associated value called the key.

The STL offers five different associative containers. Here we examine just two of them: `set` and `map`.

# The set Template

The STL `set` template takes its name from the fact that, like the mathematical set, it stores only unique values. If you try to insert a value that is already in a set, the set will be unchanged. Not surprisingly, the STL takes the implementation of the set far beyond the mathematical concept.

Internally, the values in a `set` are sorted from least to greatest, so the STL provides the ability to use an **iterator** with `begin` and `end`, or a **reverse_iterator** with `rbegin` and `rend`, to traverse the set as if it was a sorted list (most implementations use a binary search tree as shown in **FIGURE 17.13**). However, this is less efficient than traversing a sequence container.

What the `set` excels at is finding elements by their values. Thus the `find` operation is built into the `set` interface, rather than being treated as a separate algorithm. After `find` provides an **iterator** pointing to a value in a `set`, you can use it to `erase` the element or retrieve adjacent elements. Here is a table of some of the more commonly used `set` operations.