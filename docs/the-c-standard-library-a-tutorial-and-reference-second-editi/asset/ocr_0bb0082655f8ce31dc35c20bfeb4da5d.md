Thus, a list differs in several major ways from arrays, vectors, and deques:

+   - A list does not provide random access. For example, to access the fifth element, you must navigate the first four elements, following the chain of links. Thus, accessing an arbitrary element using a list is slow. However, you can navigate through the list from both end. So accessing both the first and the last elements is fast.
+   - Inserting and removing elements is fast at each position (provided you are there), and not only at one or both ends. You can always insert and delete an element in constant time, because no other elements have to be moved. Internally, only some pointer values are manipulated.
+   - Inserting and deleting elements does not invalidate pointers, references, and iterators to other elements.
+   - A list supports exception handling in such a way that almost every operation succeeds or is a no-op. Thus, you can't get into an intermediate state in which only half of the operation is complete.

The member functions provided for lists reflect these differences from arrays, vectors, and deques as follows:

+   - Lists provide front(), push_front(), and pop_front(), as well as back(), push_back(), and pop_back().
+   - Lists provide neither a subscript operator nor at(), because no random access is provided.
+   - Lists don't provide operations for capacity or reallocation, because neither is needed. Each element has its own memory that stays valid until the element is deleted.
+   - Lists provide many special member functions for moving and removing elements. These member functions are faster versions of general algorithms that have the same names. They are faster because they only redirect pointers rather than copy and move the values.

# ## 7.5.2 List Operations

# ### Create, Copy, and Destroy

The ability to create, copy, and destroy lists is the same as it is for every sequence container. See Table 7.19 for the list operations that do this. See also Section 7.1.2, page 254, for some remarks about possible initialization sources.

# ### Nonmodifying Operations

Lists provide the usual operations for size and comparisons. See Table 7.20 for a list and Section 7.1.2, page 254, for details.

# ### Assignments

Lists also provide the usual assignment operations for sequence containers (Table 7.21). As usual, the insert operations match the constructors to provide different sources for initialization (see Section 7.1.2, page 254, for details).