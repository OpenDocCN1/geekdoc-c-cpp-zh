# iterator forwardlist::erase_after (const_iterator pos)

+   - Removes the element right after the position of iterator pos.
+   - Returns the position of the following element (or end()).
+   - Calls the destructor of the removed element.
+   - Iterators and references to other elements remain valid.
+   - The caller must ensure that the iterator pos is valid, which excludes to pass end() and the position before end().
+   - The function does not throw.
+   - Passing end() or cend() of a container as pos results in undefined behavior.
+   - Provided by forward list.

# void forwardlist::erase_after (const_iterator beg, const_iterator end)

+   - Removes the elements of the range (beg,end). Note that this is not a half-open range, because it excludes both beg and end. [beg,end). For example:
+   - `coll.erase(coll.before_begin(), coll.end()); // OK; erases all elements`
+   - Returns end.
+   - Calls the destructors of the removed elements.
+   - The caller must ensure that beg and end define a valid range that is part of the container.
+   - The function does not throw.
+   - Iterators and references to other elements remain valid.
+   - Provided by forward list.

# void forwardlist::splice_after (const_iterator pos, forwardlist& source)
void forwardlist::splice_after (const_iterator pos, forwardlist&& source)

+   - Move all elements of source into *this and insert them at the position right after iterator pos.
+   - After the call, source is empty.
+   - If source and *this are identical, the behavior is undefined. Thus, the caller must ensure that source is a different list. To move elements inside the same list, you must use the following forms of splice_after().
+   - The caller must ensure that pos is a valid position of *this; otherwise, the behavior is undefined.
+   - Pointers, iterators, and references to members of source remain valid. Thus, they belong to this afterward.
+   - This function does not throw.
+   - Passing end() or cend() of a container as pos results in undefined behavior.
+   - Provided by forward list.