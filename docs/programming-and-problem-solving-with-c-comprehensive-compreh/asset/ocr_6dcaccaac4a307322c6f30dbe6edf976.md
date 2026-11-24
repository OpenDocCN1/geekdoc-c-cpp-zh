incremented in GetNextItem. The client could use the length of the list to control a loop. Another approach is to provide an observer HasNext that asks if the list contains another item that has not been seen. Let's use this second approach and explore the first approach in the exercises. Because invoking GetNextItem when HasNext is false causes an error, we must state the assumption in the documentation that there is an item to be accessed when GetNextItem is called.

What happens if a user adds or removes an item in the middle of an iteration? Nothing good, you can be sure! Depending on whether an insertion or deletion occurs before or after the iteration point, our iteration loop could end up skipping or repeating items.

We have several choices in how we handle this possibly dangerous situation. The list can handle this situation by resetting the current position when we are adding or deleting items, or it can disallow transformer operations while an iteration is taking place. We choose the latter option here by way of an assumption in the documentation. In case the user wants to restart an iteration, let's provide a ResetList method that reinitializes the current position.

```
void ResetList()
// The current position is reset to access the first item in the list
bool HasNext()
// Returns true if there is another item to be returned; false
// otherwise
ItemType GetNextItem()
// Assumptions: No transformers are called during the iteration.
// There is an item to be returned; that is, hasNext is true when
// this method is invoked
// Pre: ResetList has been called if this is not the first iteration
// Post: Returns item at the current position.
```

All we have left to write is the constructor.

```
List();
// Constructor
// Post: Empty list has been created
```

# Data Representation

As defined in Chapter 11, a one-dimensional array is a built-in data structure that consists of a fixed number of homogeneous components. One use for an array is to store a list of values. A list then is made up of an array of values and an integer variable length that tells how many list elements are stored in the array. Let's call our array data. The class construct is used to encapsulate the length and the array of values. From our previous discussion of GetNextItem, we know