end of the list. We can insert a copy of **item** into **data[length]**—that is, into the array component beyond the end of the list—to act as a sentinel. By doing so, we are guaranteed to find **item** in the list. Then we can eliminate the condition that checks for the end of the list (**index < length**).

```
bool List::IsThere(ItemType item) const // Alternative version
// Copy of item is stored at end of the list to ensure it is found
{
    int index = 0;
    data[length] = item; // Store item at position beyond end
    while (item != data[index])
        index++;
    return (index < length);
}
```

Is this algorithm really better? Eliminating a condition saves the computer the time that would be required to test it. In this case, we save time during every iteration of the loop, so the savings add up quickly. Note, however, that we are gaining efficiency at the expense of space. We must declare the array size to be one larger than the user's limit to hold the sentinel value if the list becomes full.

```
const int MAX_LENGTH = 100; // Maximum number of components + 1
```

That is, we must change the documentation to read or change the declaration of the array to be

```
ItemType data[MAX_LENGTH + 1];
```

The comment describes the processing of this loop. Recall that prototype (specification) documentation is intended for the user and contains no implementation details. If the code uses an unusual algorithm, this fact should be noted in the function's definition documentation, which is for the maintainer of the code.

# Iterators

Iterators are used with composite types to allow the user to process an entire structure component by component. To give the user access to each item in sequence, we provide three operations: one to initialize the iteration (a process analogous to **Open** with a file), one to determine if there are more items, and one to return a copy of the “next component” each time it is called. The user can then set up a loop that processes each component. We call these operations **ResetList**, **HasNext**, and **GetNextItem**. Note that **ResetList** and **HasNext** are not iterators themselves, but rather are auxiliary functions that support the iteration. Yet another type of iterator takes an operation and applies it to every element in the