
- Calls the destructors of the removed elements.
- T is the type of the sorted value:
  - For (unordered) sets and multisets, it is the type of the elements.
  - For (unordered) maps and multimaps, it is the type of the keys.
- The function does not invalidate iterators and references to other elements.
- The function may throw if the comparison test or hash function object throws.
- Provided by set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap.
- For (forward) lists, remove() provides the same functionality (see Section 8.8.1, page 420). For other containers, the remove() algorithm can be used (see Section 11.7.1, page 575).

```
iterator container::erase (const_iterator pos)
```

- Removes the element at the position of iterator pos.
- Returns the position of the following element (or end()).
- Calls the destructor of the removed element.
- The caller must ensure that the iterator pos is valid. For example:
  call.erase(call.end()); // ERROR => undefined behavior
- For vectors and deques, this operation might invalidate iterators and references to other elements.
- For all other containers, iterators and references to other elements remain valid.
- For vectors, deques, and lists, the function does not throw. For associative and unordered containers, the function may throw if the comparison test or hash function object throws.
- Before C++11, the return type was void for associative containers, and type iterator was used instead of const_iterator.
- For sets that use iterators as elements, calling erase() might be ambiguous since C++11. For this reason, C++11 currently gets fixed to provide overloads for both erase(iterator) and erase(const_iterator).
- Provided by vector, deque, list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
iterator container::erase (const_iterator beg, const_iterator end)
```

- Removes the elements of the range [beg,end).
- Returns the position of the element that was behind the last removed element on entry (or end()).
- As always for ranges, all elements, including beg but excluding end, are removed.
- Calls the destructors of the removed elements.
- The caller must ensure that beg and end define a valid range that is part of the container.
- For vectors and deques, this operation might invalidate iterators and references to other elements.
- For all other containers, iterators and references to other elements remain valid.
- For vectors, deques, and lists the function does not throw. For associative and unordered containers, the function may throw if the comparison test or hash function object throws.
- Before C++11, the return type was void for associative containers and type iterator was used instead of const_iterator.
- Provided by vector, deque, list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

```
void container::pop_front ()
```

- Removes the first element of the container.
- Is equivalent to
  container.erase(container.begin())
  or for forward lists, to
  container.erase_after(container.before_begin())
- If the container is empty, the behavior is undefined. Thus, the caller must ensure that the container contains at least one element (empty()).
- The function does not throw.
- Iterators and references to other elements remain valid.
- Provided by deque, list, forward list.

```
void container::pop_back ()
```

- Removes the last element of the container.
- Is equivalent to
  container.erase(prev(container.end()))
- If the container is empty, the behavior is undefined. Thus, the caller must ensure that the container contains at least one element (empty()).
- The function does not throw.
- Iterators and references to other elements remain valid.
- For strings, it is provided since C++11.
- Provided by vector, deque, list, string.

```
void container::clear ()
```

- Removes all elements (empties the container).
- Calls the destructors of the removed elements.
- Invalidates all iterators and references to the container.
- For vectors, deques, and strings, it even invalidates any past-the-end-iterator, which was returned by end() or cend().
- The function does not throw (before C++11, for vectors and deques, the function could throw if the copy constructor or assignment operator throws).
- Provided by vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

## 8.7.4 Resizing

```
void container::resize(size_type num)
void container::resize(size_type num, const T& value)
```

- Change the number of elements to num.
- If size() is num on entry, they have no effect.
- If num is greater than size() on entry, additional elements are created and appended to the end of the container. The first form creates the new elements by calling their default constructor; the second form creates the new elements as copies of value.
- If num is less than size() on entry, elements are removed at the end to get the new size. In this case, they call the destructor of the removed elements.
- For vectors and deques, this operation might invalidate iterators and references to other elements. For all other containers, iterators and references to other elements remain valid.
- For vectors and deques, these functions either succeed or have no effect, provided that the constructor or the assignment operator of the elements doesn't throw. For lists and forward lists, the functions either succeed or have no effect.
- Before C++11, value was passed by value.
- For strings, value is passed by value.
- Provided by vector, deque, list, forward list, string.

## 8.8 Special Member Functions for Lists and Forward Lists

### 8.8.1 Special Member Functions for Lists (and Forward Lists)

```
void list::remove(const T& value)
void list::remove_if(UnaryPredicate op)
```

- remove() removes all elements with value value.
- remove_if() removes all elements for which the unary predicate op(elem) yields true.
- Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
- Both call the destructors of the removed elements.
- The order of the remaining arguments remains stable.
- This is the special version of the remove() algorithm, which is discussed in Section 11.7.1, page 575.
- T is the type of the container elements.
- For further details and examples, see Section 7.5.2, page 294.
- The functions may throw only if the comparison of the elements may throw.
- Provided by list, forward list.

```
void list::unique ()
```

```
void list::unique (BinaryPredicate op)
```

- Remove subsequent duplicates of (forward) list elements so that the value of each element is different from that of the following element.
- The first form removes all elements for which the previous values are equal.
- The second form removes all elements that follow an element e and for which the binary predicate op(elem,e) yields true. In other words, the predicate is not used to compare an element with its predecessor; the element is compared with the previous element that was not removed.
- Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
- Both call the destructors of the removed elements.
- These are the special versions of the unique() algorithms (see Section 11.7.2, page 578).
- The functions do not throw if the comparisons of the elements do not throw.
- Provided by list, forward list.

```
void list::splice (const_iterator pos, list& source)
```

```
void list::splice (const_iterator pos, list&& source)
```

- Move all elements of the list source into *this and insert them at the position of iterator pos.
- After the call, source is empty.
- If source and *this are identical, the behavior is undefined. Thus, the caller must ensure that source is a different list. To move elements inside the same list, you must use the following forms of splice().
- The caller must ensure that pos is a valid position of *this; otherwise, the behavior is undefined.
- Pointers, iterators, and references to members of source remain valid. Thus, they belong to this afterward.
- This function does not throw.
- The second form is available since C++11. Before C++11, type iterator was used instead of const_iterator.
- Provided by list.

```
void list::splice (const_iterator pos, list& source, const_iterator sourcePos)
```

```
void list::splice (const_iterator pos, list&& source, const_iterator sourcePos)
```

- Move the element at the position sourcePos of the list source into *this and insert it at the position of iterator pos.
- source and *this may be identical. In this case, the element is moved inside the list.
