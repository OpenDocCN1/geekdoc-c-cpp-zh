```
bool List::IsFull() const
{
  return (length == MAX_LENGTH);
}
```

# The GetLength Operation

This operation simply returns to the client the current length of the list.

```
int List::GetLength() const
{
  return length;
}
```

# Insertion and Deletion

To devise an algorithm for inserting a new item into the list, we first observe that we are working with an unsorted list. Nothing in the specification indicates that the values have to be maintained in any particular order. As a consequence, we can store a new value into the next available position in the array—data[length]—and then increment length. This algorithm brings up two questions: Do we need to check that the list has room for the new item? Do we need to be sure the item isn’t in the list before we attempt to store it there? The answer to both questions is no. To see why, look back at the precondition on the Insert prototype in the specification:

```
void Insert(ItemType item);
// Pre: List is not full and item is not in the list
// Post: item is in the list and length has been incremented
```

The user is responsible for checking these two conditions; this code is written assuming the precondition is true.

```
void List::Insert(ItemType item)
{
  data[length] = item;
  length++;
}
```

Deleting a component from a list consists of two steps: finding the component and removing it from the list. Before we can write the algorithm, we must know what to do if the component is not there. Delete can mean “Delete, if it’s there” or “Delete, we know it is there” or “Delete one copy” or “Delete all copies.” In our discussion of the delete operation earlier, we chose to make this operation mean “Delete, if it’s there.” This decision is reflected in the Delete prototype’s documentation.

```
void Delete(ItemType item);
// Post: item is not in the list
```

We must start at the beginning of the list and search for the value to be deleted. If we find it, how do we remove it? We take the last value in the list (the one stored in data[length-1]), put it where the item to be deleted is located, and then decrement length. Moving the last item from its original position is appropriate only for an unsorted list because we don’t need to preserve the order of the items in the list.

The definition “Delete, if it’s there” requires a searching loop with a compound condition. We examine each component in turn and stop looking when we find the item to be deleted or when we have looked at all the items and know that it is not there.