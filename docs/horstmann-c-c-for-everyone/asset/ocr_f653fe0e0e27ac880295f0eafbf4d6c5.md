If the iterator points past the end of the list, then the position pointer is NULL. In that case, the previous member function uses the container pointer to move the iterator back from the past-the-end position to the last element of the list. (This is only one possible choice for implementing the past-the-end position. Another choice would be to store an actual dummy node at the end of the list. Some implementations of the standard list class do just that.)

# 13.2.2 Implementing Iterators

Iterators are created by the begin and end member functions of the List class. The begin function creates an iterator whose position pointer points to the first node in the list. The end function creates an iterator whose position pointer is NULL.

```
Iterator List::begin()
{
   Iterator iter;
   iter.position = first;
   iter.container = this;
   return iter;
}
```

```
Iterator List::end()
{
   Iterator iter;
   iter.position = NULL;
   iter.container = this;
   return iter;
}
```

The next function (which is the equivalent of the ++ operator) advances the iterator to the next position. This is a very typical operation in a linked list; let us study it in detail. The position pointer points to the current node in the list. That node has a data member next. Because position is a node pointer, you use the -> operator to access the data member next:

That next data member is itself a pointer, pointing to the next node in the linked list (see Figure 4). To make position point to that next node, write

```
position = position->next;
```

Thus, the next function is simply:

```
void Iterator::next()
{
   position = position->next;
}
```

Note that you can evaluate position->next only if position is not NULL, because it is an error to dereference a NULL pointer. That is, it is illegal to advance the iterator once it is in the past-the-end position. Our implementation does not check for this error; neither does the implementation of the standard C++ library.

The previous function (which is the equivalent of the -- operator) is a bit more complex. In the ordinary case, you move the position backward with the instruction

```
position = position->previous;
```