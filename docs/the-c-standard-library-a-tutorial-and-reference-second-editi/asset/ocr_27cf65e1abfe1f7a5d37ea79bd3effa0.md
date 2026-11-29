+   • If source is a different list, it contains one element less after the operation.
+   • The caller must ensure that pos is a valid iterator of *this, that sourcePos is a valid iterator of source, and that sourcePos is not source.end(); otherwise, the behavior is undefined.
+   • Pointers, iterators, and references to members of source remain valid. Thus, they belong to this afterward.
+   • This function does not throw.
+   • The second form is available since C++11. Before C++11, type iterator was used instead of const_iterator.
+   • Provided by list.

```
void list::splice (const_iterator pos, list& source,
                   const_iterator sourceBeg, const_iterator sourceEnd)
void list::splice (const_iterator pos, list&& source,
                   const_iterator sourceBeg, const_iterator sourceEnd)
```

+   • Move the elements of the range [sourceBeg,sourceEnd) of the list source to *this and insert them at the position of iterator pos.
+   • source and *this may be identical. In this case, pos must not be part of the moved range, and the elements are moved inside the list.
+   • If source is a different list, it contains fewer elements after the operation.
+   • The caller must ensure that pos is a valid position of *this and that sourceBeg and sourceEnd define a valid range that is part of source; otherwise, the behavior is undefined.
+   • Pointers, iterators, and references to members of source remain valid. Thus, they belong to this afterward.
+   • This function does not throw.
+   • The second form is available since C++11. Before C++11, type iterator was used instead of const_iterator.
+   • Provided by list.

```
void list::sort ()
void list::sort (Compare cmpPred)
```

+   • Sort the elements.
+   • The first form sorts all elements with operator <.
+   • The second form sorts all elements by calling cmpPred to compare two elements: op(elem1,elem2)
+   • The order of elements that have an equal value remains stable unless an exception is thrown.
+   • These are the special versions of the sort() and stable_sort() algorithms (see Section 11.9.1, page 596).
+   • Provided by list, forward list.