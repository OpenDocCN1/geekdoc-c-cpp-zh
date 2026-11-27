# The Recursive add Member Function

Notice that the recursive add member function

```
ListNode addHelper( Node* list, double value);
```

takes as parameters an input list and a value and returns to the list that results from adding the value to the list. Technically the function takes as its first parameter a pointer to the head of a linked list and returns a pointer to the head of the resulting list. Line 21 of the code listing of NumberedList.h shows how the recursive function is called to add a value to the list.

Let's see how the add function works. If the input list is empty, addHelper() function creates a new node containing the value and returns a pointer to that node:

```
return new ListNode(value);
```

If the list is not empty, the function proceeds as follows. First, it splits the input list into its constituent head node and tail.

```
ListNode* tail = addHelper( // fix the tail head->next ); // list now points to the tail
```

The tail is shorter than the original input list, and is therefore closer to the base case. Therefore, we can recursively add the value to the tail of the list, resulting in a “bigger” tail:

```
ListNode* biggerHead = addHelper( value);
```

Finally, the original head, which is being pointed to by oldHead, is reattached to the bigger tail, and a pointer to the original head is returned:

```
head->next = biggerHead; // Reattach the head return head; // return pointer to segmented list
```

Putting all of this together, we get the following code for the add function:

```
42 MemberFunction::ListNode MemberNode::addHelper( Node* list, double value)
```