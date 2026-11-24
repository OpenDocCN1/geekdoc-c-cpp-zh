# Type

+   List

# Domain

Each instance of type `List` is a collection of up to `MAX_LENGTH` components, each of type `ItemType`.

# Operations

+   Create an initially empty list.
+   Is the list empty?
+   Is the list full?
+   Get the current length of the list.
+   Insert an item into the list.
+   Delete an item from the list.
+   Is an item in the list?
+   Iterate through the list, returning each item in turn.

This list of operations differs somewhat from the one listed for the IntList ADT that we defined in Chapter 12. First, we have thought about the operations we might need within the context of a specific example. Second, we have used the object-oriented form of operations, in which the name gives an indication of exactly what the operation does. From this representation of our ADT, we can begin to form the specification for the class that will eventually implement the List ADT.

# Refining Responsibilities

Let's go back through the responsibilities, refining them and converting them into function headings. Because we are designing a general-purpose class, we will ask simplified questions that exemplify how we believe the class may be employed. Because the class is intended for widespread use, we should pay special attention to the documentation right from the design stage.

The observers, the tests for full and empty lists, and returning the number of items need no further discussion. Here are their function headings with the appropriate documentation:

```
bool IsEmpty() const;
// Post: Returns true if list is empty; false otherwise

bool IsFull() const;
// Post: Returns true if list if full; false otherwise

int GetLength() const;
// Post: Returns the length of the list

The observer that checks whether an item is in the list must take the item as a parameter.
Calling this method isThere makes sense.

bool IsThere(ItemType item ) const;
// Post: Returns true if item is in the list and false otherwise
```