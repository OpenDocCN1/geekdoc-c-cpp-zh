The first method is useful when we are creating a node to put at the end of a linked list, while
the second method is useful when the newly created node is to be inserted at a place in the list
where it will have a successor.

Using this new declaration of a node, we can create the previous list of 12.5 followed
by 13.5 with much shorter code:

```
ListNode *secondPtr = new ListNode(13.5);
ListNode *head = new ListNode(12.5, secondPtr);
```

We can actually dispense with the second pointer and write the above code as:

```
ListNode *head = new ListNode(13.5);
head = new ListNode(12.5, head);
```

This code is equivalent to what precedes it because the assignment statement

```
head = new ListNode(12.5, head);
```

is evaluated from right to left: first the old value of head is used in the constructor, and then
the address returned from the new operator is assigned to head, becoming its new value.

# Building a List

Using the constructor version of ListNode, it is very easy to create a list by reading values
from a file and adding each newly read value to the beginning of the list of values already
accumulated. For example, using numberList for the list head, and numberFile for the
input file object, the following code will read in numbers stored in a text file and arrange
them in a list:

```
ListNode *numberList = NULL;
double number;
while (numberFile >> number)
{
   // Create a node to hold this number
   numberList = new ListNode(number, numberList);
}
```

# Traversing a List

The process of beginning at the head of a list and going through the entire list while doing
some processing at each node is called traversing the list. For example, we would have to
traverse a list if we needed to print the contents of every node in the list. To traverse a list,
say one whose list head pointer is numberList, we take another pointer ptr and point it to
the beginning of the list:

```
ListNode *ptr = numberList;
```

We can then process the node pointed to by ptr by working with the expression *ptr, or by
using the structure pointer operator ->. For example, if we needed to print the value at the
node, we could write the code

```
cout << ptr->value;
```