Here is the coded version of this algorithm:

```
void SortedList::Delete( ItemType item)
// Calls helper function BinarySearch to find if the item is in the list
// and the index position if there
{
    bool found;    // True if item is found
    int position;  // Position of item, if found
    int index;     // Index and loop control variable

    BinarySearch(item, found, position);

    if (found)
    {
        // Shift data[position..length-1] up one position
        for (index = position; index < length - 1; index++)
            data[index] = data[index+1];
        length--;
    }
}
```

Here is a similar client program that reads words, rather than numbers: