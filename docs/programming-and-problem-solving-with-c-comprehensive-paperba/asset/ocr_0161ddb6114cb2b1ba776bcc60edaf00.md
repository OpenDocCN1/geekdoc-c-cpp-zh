# # 13.4 Sorted Lists

In the List class, both of the searching algorithms assume that the list to be searched is unsorted. A drawback to searching an unsorted list is that we must scan the entire list to discover that the search item is not there. Think what it would be like if your city telephone book contained people's names in random order rather than alphabetical order. To look up Mary Anthony's phone number, you would have to start with the first name in the phone book and scan sequentially, page after page, until you found it. In the worst case, you might have to examine tens of thousands of names, only to find out that Mary's name is not in the book.

Of course, telephone books *are* alphabetized, and the alphabetical ordering makes searching easier. If Mary Anthony's name is not in the book, you discover this fact quickly by starting with the As and stopping the search as soon as you have passed the place where her name should be.

Let's define a sorted list ADT in which the components always remain in order by value, no matter which operations are applied. Following is the `SortedList.h` file that contains the declaration of a `SortedList` class.

```
// SPECIFICATION FILE (SortedList.h)
// This file gives the specification of a SortedList abstract data
// type. The components are assumed to be in order by value.
// ****************************************************************
const int MAX_LENGTH = 100; // Maximum number of components
typedef int ItemType; // Type of each component
class SortedList
{
public:
    // Action responsibilities
    void Insert(ItemType item);
    // Pre: List is not full; item is not in the list, and
    // the list items are sorted in ascending order
    // Post: Item is in the list; length has been incremented, and
    // the list items are sorted in ascending order
    void Delete(ItemType item);
    // Pre: The list items are sorted in ascending order
    // Post: Item is not in the list and the list items are sorted
    // in ascending order
    void ResetList();
    // The current position is reset to access the first item in the list
    ItemType GetNextItem();
    // Assumptions: No transformers are called during the iteration.
    // There is an Item to be returned; that is, HasNext is true when
    // this method is invoked.
    // Pre: ResetList has been called if this is not the first iteration.
    // Post: Returns item at the current position.
```