+   - 14.3.1 What is a dynamic linked list? (p. 727)
+   - 14.3.2 What is a dynamic data structure? (p. 727)
+   - 14.3.3 What do we use to get access to the first node in a dynamic linked list? (p. 727)
+   - 14.3.4 Consider the task of adding a new node to a linked list of integers that already contains a single node. Describe the process of adding this new node to the existing linked list. (pp. 731–733)

# ## 14.4 Dynamic Implementation of ADT List

Now that we have looked at two examples of creating a dynamic linked list, let’s examine the algorithms that process nodes in a linked list. We need to be able to insert a node into a list, delete a node from a list, search for a node, and traverse the list. For each of these operations, we make use of the fact that NULL is in the link member of the last node. NULL can be assigned to any pointer variable; it means that the pointer points to nothing. Its importance lies in the fact that we can compare the link member of each node to NULL, thereby determining when we have reached the end of the list.

As we develop these algorithms, we do so in the context of the ADT List. Here are the prototypes for the class List, which form the specification for the data type.

```
List();
// Constructor
// Post: Empty list has been created

// Action responsibilities
void Insert(ItemType item);
// Pre: List is not full and item is not in the list
// Post: item is in the list and length has been incremented
void Delete(ItemType item);
// Pre: item is not in the list
// Post: item is not in the list
void ResetList();
// Post: The current position is reset to the first item in the list
ItemType GetNextItem();
// Assumptions: No transformers are called during the iteration.
// There is an item to be returned; that is, HasNext is true when
// this method is invoked.
// Pre: ResetList has been called if this is not the first iteration.
// Post: Returns item at the current position.

// Knowledge responsibilities
int GetLength() const;
// Post: Returns the length of the list
bool IsEmpty() const;
// Post: Returns true if list is empty; false otherwise
bool IsFull() const;
// Post: Returns true if list is full; false otherwise
bool HasNext(ItemType item) const;
// Post: Returns true if item is in the list; false otherwise
bool HasNext() const;
// Post: Returns true if there is another item to be returned; false
// otherwise
```