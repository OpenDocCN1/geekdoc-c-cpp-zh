
the components in place. We do not have to use a second array; we can put a value into its proper place in the list by having it swap places with the component currently in that position.

We can state the algorithm as follows: We search for the smallest value in the list and exchange it with the component in the first position in the list. We search for the next-smallest value in the list and exchange it with the component in the second position in the list. This process continues until all the components are in their proper places. FIGURE 13.5 illustrates how this algorithm works.

Observe that we perform length-1 passes through the list because count runs from 0 through length-2. The loop does not need to be executed when count equals length-1 because the last value, data[length-1], is in its proper place after the preceding components have been sorted. This sort, known as the straight selection sort, belongs to a class of sorts called selection sorts.

There are many types of sorting algorithms. Selection sorts are characterized by finding the smallest (or largest) value left in the unsorted portion at each iteration and swapping it with the value indexed by the iteration counter. Swapping the contents of two variables requires a temporary variable so that no values are lost (see FIGURE 13.6).

Here is the code for the sorting operation of the List class. Note that the documentation for the function declaration says what the function does; the documentation for the function definition says how the function does it.

![](img/072322c3be4443731901ac3fb2a79d1a_705_0.png)

![](img/072322c3be4443731901ac3fb2a79d1a_705_1.png)

```
void Sort():
// Post: List items have been put into ascending order either alphabetical
//       or numeric depending on ItemType.
void List::Sort ()
// Post: Straight selection sort has been used to sort the list items
{
    ItemType temp;
    int passCount;        // Outer loop control variable
    int searchIndex;      // Inner loop control variable
    int minIndex;         // Index of minimum so far

    for (passCount = 0; passCount < length - 1; passCount++)
    {
        minIndex = passCount;
        // Find the index of the smallest component
        // in data[passCount..length-1]
        for (searchIndex = passCount + 1; searchIndex < length;
             searchIndex++)
            if (data[searchIndex] < data[minIndex])
                minIndex = searchIndex;
        // Swap data[minIndex] and data[passCount]
        temp = data[minIndex];
        data[minIndex] = data[passCount];
        data[passCount] = temp;
    }
}
```

We are looking for the minimum value in the rest of the list (data[passCount] through data[length-1]) on each pass through the loop. Therefore, minIndex is initialized to passCount and the inner loop runs from searchIndex equal to passCount+1 through length-1. Upon exit from the inner loop, minIndex contains the position of the smallest value. (Note that the if statement is the only statement in the loop.)

We may also swap a component with itself—an event that occurs if no value in the remaining list is smaller than data[passCount]. We could avoid this unnecessary swap by checking whether minIndex is equal to passCount. Because this comparison would be made in each iteration of the outer loop, it is more efficient not to check for this possibility and just to swap something with itself occasionally. If the components we are sorting are much more complex than simple numbers, we might reconsider this decision.

Here is the line inserted in the temperature program and the correct output with the values sorted.

```
temps.Sort();
```

```
Valid readings in sorted order.
61
65
66
66
67
68
69
70
71
72
75
77
78
81
82
87
87
119
120
123
140
```

## SOFTWARE MAINTENANCE CASE STUDY: Enhancing Class List with a Sort

This algorithm sorts the components into ascending order. To sort them into descending order, we would scan for the maximum value instead of the minimum value. To do so, we would simply change the relational operator in the inner loop from < to >. Of course, minIndex would no longer be an appropriate identifier and should be changed to maxIndex.

By providing the user of the List class with a sorting operation, we have not turned our unsorted list ADT into a sorted list ADT. The Insert and Delete algorithms we wrote do not preserve ordering by value. Insert places a new item at the end of the list, regardless of its value, and Delete moves the last item to a different position in the list. After Sort has executed, the list items remain in sorted order only until the next insertion or deletion takes place. In the next section, we look at a sorted list ADT in which all the list operations cooperate to preserve the sorted order of the list components.

- 13.3.1 Where do we insert a new value into a list that isn't sorted? (p. 674)

- 13.3.2 If an item isn't in the list, what does a linear search discover that it is missing? (p. 675)

- 13.3.3 What are the major steps in deleting a value from a list? (p. 674)

- 13.3.4 How many For loops are there in an implementation of a selection sort? (pp. 677–679)

- 13.3.5 To create an empty list, what must the length member of the ListADT be initialized to? (p. 673)

- 13.3.6 What must the IsEmpty operation check to determine if a list is empty? (p. 673)

- 13.3.7 In your own words, what does sequential search do to find an element in the list? (p. 675)

## 13.4 Sorted Lists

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

    // Knowledge responsibilities
    bool IsEmpty() const;
    // Post: Returns true if list is empty; false otherwise
    bool IsFull() const;
    // Post: Returns true if list if full; false otherwise
    int GetLength() const;
    // Post: Returns the length of the list
    bool IsThere(ItemType item) const;
    // Post: Returns true if item is in the list and false otherwise
    bool HasNext() const;
    // Returns true if there is another item to be returned; false
    // otherwise
    SortedList();
    // Constructor
    // Post: Empty list has been created
private:
    int length;
    int currentPos;
    ItemType data[MAX_LENGTH];
    void BinarySearch(ItemType item, bool& found, int& position);
};
```

How does the declaration of `SortedList` differ from the declaration of our original `List` class? Apart from a few changes in the documentation comments, there are only two differences:

- 1. The `SortedList` class does not supply a sorting operation to the client. Such an operation is not needed, because the list components are assumed to be kept in sorted order at all times.

- 2. The `SortedList` class has an additional class member in the private part: a `BinarySearch` function. This function is an auxiliary ("helper") function that is used only by other class member functions and is inaccessible to clients. We discuss its purpose when we examine the class implementation.

Let's look at which changes, if any, are required in the algorithms for the ADT operations, given that we are now working with a sorted list instead of an unsorted list.

### Basic Operations

The algorithms for the class constructor, IsEmpty, IsFull, GetLength, ResetList, HasNext, and GetNextItem are identical to those used for the `List` class. The constructor sets the private data member `length` to 0, `IsEmpty` reports whether `length` equals 0, `IsFull` reports whether `length` equals `MAX_LENGTH`, `GetLength` returns the value of `length`, and the three iteration-related functions set up subsequent iterations, determine whether there is an unseen item, and get the next item.
