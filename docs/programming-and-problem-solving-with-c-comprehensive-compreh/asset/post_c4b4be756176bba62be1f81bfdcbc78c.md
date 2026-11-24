
## temps.dat

![](img/bd41361c8cd4e736eeb035c1237fbe0f_901_0.png)

Given an implementation of the List class, this is the expected output file:

## temps.ans

```
No. of unique readings: 20
70
68
69
72
123
87
200
82
140
81
75
78
77
65
66
119
61
71
120
77
Readings without value of 200.
70
68
69
72
123
87
77
82
140
81
75
78
77
65
66
119
61
71
120
```

We now consider how to implement each of the ADT operations, given that the list items are stored in an array.

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_902_0.png)

- 13.2.1 What are the observer methods of the List ADT discussed in this section? (p. 666)
- 13.2.2 What are the transformer methods of the List ADT discussed in this section? (p. 667)
- 13.2.3 Which two members of a list class are used to represent the data in a list? (p. 668)

## 13.3 Implementation of List ADT

### Basic Operations

As we discussed in Chapter 12, an ADT should be implemented in C++ by using a pair of files: the specification file (such as the preceding list.h file) and the implementation file, which contains the implementations of the class member functions. Here is how the implementation file list.cpp starts out:

```
// IMPLEMENTATION FILE (list.cpp)
// This file implements the List class member functions
*************************************************************
#include "List.h"
#include <iostream>
using namespace std;
```

Let's look now at the implementations of the basic list operations.

### Creating an Empty List

As we saw in Figure 13.4, the list exists in the array elements data[0] through data[length-1]. To create an empty list, it is sufficient to set the length member to 0. We do not need to store any special values into the data array to make the list empty, because only those values in data[0] through data[length-1] are processed by the list algorithms. We also need to set currentPos to 0 to initialize the list for an iteration. We will have more to say about this initialization choice when we look at the implementation of the GetNextItem function.

```
List::List()
{
   length = 0;
   currentPos = 0;
}
```

### The IsEmpty Operation

This operation returns true if the list is empty and false if the list is not empty. Using our convention that length equals 0 if the list is empty, the implementation of this operation is straightforward.

```
bool List::IsEmpty() const
{
    return (length == 0);
}
```

### The IsFull Operation

The list is full if there is no more room in the array holding the list items—that is, if the list length equals MAX_LENGTH.

```
bool List::IsFull() const
{
    return (length == MAX_LENGTH);
}
```

### The GetLength Operation

This operation simply returns to the client the current length of the list.

```
int List::GetLength() const
{
    return length;
}
```

### Insertion and Deletion

To devise an algorithm for inserting a new item into the list, we first observe that we are working with an unsorted list. Nothing in the specification indicates that the values have to be maintained in any particular order. As a consequence, we can store a new value into the next available position in the array—data[length]—and then increment length. This algorithm brings up two questions: Do we need to check that the list has room for the new item? Do we need to be sure that the item isn’t in the list before we attempt to store it there? The answer to both questions is no. To see why, look back at the precondition on the Insert

```
void Insert(ItemType item);
```

in the specification:

```
// Pre: List is not full and item is not in the list
// Post: Item is in the list and length has been incremented
```

The user is responsible for checking these two conditions; this code is written assuming the precondition is true.

```
void List::Insert(ItemType item)
{
    data[length] = item;
    length++;
}
```

Deleting a component from a list consists of two steps: finding the component and removing it from the list. Before we can write the algorithm, we must know what to do if the component is not there. Delete can mean “Delete, if it’s there” or “Delete one copy” or “Delete all copies.” In our discussion of the delete operation earlier, we chose to make this operation mean “Delete, if it’s there.” This decision is reflected in the **Delete** prototype’s documentation.

```
void List::Delete(ItemType item);
// Post: Item is not in the list
```

We must start at the beginning of the list and search for the value to be deleted. If we find it, how do we remove it? We take the last value in the list (the one stored in **data[length-1]**), put it where the item to be deleted is located, and then decrement **length**. Moving the last item from its original position is appropriate only for an unsorted list because we don’t need to preserve the order of the items in the list.

The definition “Delete, if it’s there” requires a searching loop with a compound condition. We examine each component in turn and stop looking when we find the item to be deleted or when we have looked at all the items and know that it is not there.

```
void List::Delete(ItemType item)
{
    int index = 0;
    while (index < length && item != data[index])
        index++;
    if (index < length) // Item found
    {
        data[index] = data[length-1];
        length--;
    }
}
```

To see how the While loop and the subsequent If statement work, let’s look at the two possibilities: either **item** is in the list or it is not. If **item** is in the list, the loop terminates when the expression **index < length** is **true** and the expression **item != data[index]** is false. After the loop exit, the If statement finds the expression **index < length** to be **true** and removes the item. Conversely, if **item** is not in the list, the loop terminates when the expression index < length is false—that is, when index becomes equal to length. Subsequently, the If condition is false, and the function returns without changing anything.

### Sequential Search

In the Delete function, the algorithm we used to search for the item to be deleted is known as a sequential or linear search in an unsorted list. We use the same algorithm to implement the IsThere function of the List class.

```
bool List::IsThere(ItemType item) const
{
  int index = 0;   // Index variable
  while (index < length && item != data[index])
    index++;
  return (index < length);
}
```

This algorithm is called a sequential search because it starts at the beginning of the list and looks at each item in sequence. We stop the search as soon as we find the item we are looking for (or when we reach the end of the list, at which point we conclude that the desired item is not present in the list).

We can use this algorithm in any program requiring a list search. In the form shown here, it searches a list of ItemType components, provided ItemType is an integral type or the string class; that is, values of ItemType can be compared using the relational operators. However, using the relational operators between floating-point values may give unexpected results. Perhaps a note should be added to the specification file giving this warning.

This sequential search algorithm begins at the beginning of the list and searches forward. We could just as easily have begun searching from the last item backward. How would we modify the algorithm to begin at the end? We would initialize index to length-1 and decrement index each time through the loop, stopping when we found the item we wanted or when index became -1. These changes are highlighted in the following code:

```
bool List::IsThere(ItemType item) const
{
  int index = length-1;   // Index variable
  while (index >= 0 && item != data[index])
    index--;
  return (index < length);
}
```

Before we leave this search algorithm, let's introduce a variation that makes the program more efficient, albeit a little more complex. The While loop contains a compound condition: It stops when it either finds item or reaches the
