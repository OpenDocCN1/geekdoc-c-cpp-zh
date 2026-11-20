Count is a property that returns the current number of items in the list. The items in the list may be accessed through the default indexed property, and you can get and set values in this way. Note that you cannot increase the capacity of a list using the default indexed property. If you use an index outside the current range of items in the list, an exception is thrown.

You could also sum the items in the list like this:

```
```
for each(int n in numbers)
    sum += n;
```
```

You have a wide range of other functions you can apply to a list, including functions for removing elements, and sorting and searching the contents of the list.

# LinkedList<T> — A Generic Doubly Linked List

LinkedList<T> defines a linked list with forward and backward pointers so you can iterate through the list in either direction. You could define a linked list that stores floating-point values like this:

```
```
LinkedList<double>^ values = gcnew LinkedList<double>;
```
```

You could add values to the list like this:

```
```
for(int i = 0; i<1000; i++)
    values->AddLast(2.5*i);
```
```

The AddLast() function adds an item to the end of the list. You can add items to the beginning of the list by using the AddFirst() function. The Find() function returns a handle of type LinkedListNode<T>^ to a node in the list containing the value you pass as the argument to Find(). You could use this handle to insert a new value before or after the node that you found. For example:

```
```
LinkedListNode<double>^ node = values->Find(20.0);    // Find node containing 20.0
if(node)
    values->AddBefore(node, 19.9);    // Insert 19.9 before node
```
```

The first statement finds the node containing the value 20.0. If it does not exist, the Find() function returns nullptr. The last statement that is executed if node is not nullptr adds a new value of 19.9 before node. You could use the AddAfter() function to add a new value after a given node. Searching a linked list is relatively slow because it is necessary to iterate through the elements sequentially.

You could sum the items in the list like this:

```
```
double sumd = 0;
for each(double v in values)
    sum += v;
```
```

The for each loop iterates through all the items in the list and accumulates the total in sum.

The Count property returns the number of items in the linked list, and the First and Last properties return the values of the first and last items.