```
bool SortedList::IsThere (ItemType item) const
// Calls helper function BinarySearch to look for item
{
    bool found;
    int position;
    BinarySearch(item, found, position);
    return found;
}
```

The body of IsThere calls BinarySearch, obtaining the result of the search in the variables found and position. Like the children's game of Pass It On, IsThere receives the value of found from BinarySearch and simply passes it on to the client (via Return statement). The body of IsThere is not interested in where the item was found, so it ignores the value returned in the position argument. Why did we include this third argument when we designed BinarySearch? The answer is that the Delete operation, which we look at next, calls BinarySearch and does use the position argument.

# Deletion

In the List class's Delete function, we deleted an item by moving up the last component in the list to fill the deleted item's position. Although this algorithm is fine for unsorted lists, it won't work for sorted lists. Moving the last component to an arbitrary position in the list is almost certain to disturb the sorted order of the components. Instead, we need a new algorithm for sorted lists.

Let's call BinarySearch to tell us the position of the item to be deleted. Then we can “squeeze out” the deleted item by shifting up all the remaining array elements by one position:

+   - If found
+   - Shift remainder of list up
+   - Decrement length

The algorithm for Shift List Up is

| Set data[position] | = data[position+1] |
| Set data[position+1] | = data[position+2] |
| . | . |
| . | . |
| . | . |