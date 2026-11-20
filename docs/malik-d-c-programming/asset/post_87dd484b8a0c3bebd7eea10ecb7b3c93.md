
- h. A single linked list can be traversed in either direction. (2, 4, 5)
- i. In a linked list, nodes are always inserted either at the beginning or the end because a linked list is not a random-access data structure. (4, 5, 8, 9)
- j. The head pointer of a linked list should not be used to traverse the list. (2, 4, 7)
- k. The two most common operations on iterators are ++ and * (the dereferencing operator). (6)
- l. The function initializeList of the class linkedListType initializes the list by only setting the pointers first and last to nullptr. (7)
- m. The function search of the class unorderedLinkedList searches the linked list sequentially, while the function search of the class orderedLinkedList searches the list using a binary search algorithm because the data in an orderedLinkedList object is sorted. (8, 9)
- n. A doubly linked list can be traversed in either direction. (10)

- 2. Describe the two typical components of a single linked list node. (1)
- 3. What is stored in the link field of the last node of a nonempty single linked list? (2)
- 4. Suppose that first is a pointer to a linked list. What is stored in first? (2)
- 5. Suppose that the fourth node of a linked list is to be deleted, and p points to the fourth node. Why do you need a pointer to the third node of the linked list? (3)

Consider the linked list shown in Figure 16-50. Assume that the nodes are in the usual info-link form. Use this list to answer Exercises 6 through 14. If necessary, declare additional variables. (Assume that list, current, temp, trail, and last are pointers of type nodeType.)

![](img/aa84ba351d82a9d82a66bc1df372151c_1203_0.png)

FIGURE 16-50 Linked list for Exercises 6 through 14

- 6. What is the output, if any, of each of the following C++ statements? (3, 4)
  - a. `cout << current->info;`
  - b. `current = current->link;
     cout << current->info;`
  - c. `cout << temp->link->link->info;`
  - d. `trail->link = nullptr;
     cout << trail->info;`
  - e. `cout << last->link->info;`

- 7. What is the value of each of the following relational expressions? (3, 4)
  - a. current->link == temp
  - b. temp->link->link->info == 50
  - c. trail->link->link == 0
  - d. last->link == nullptr
  - e. list == current

- 8. What are the effects, if any, of each of the following C++ statements? (3, 4)
  - a. trail->link = nullptr;
     delete last;
  - b. temp->link = trail;
  - c. list->info = 19;
  - d. current = current->link;
     current->link = temp->link;

- 9. Write C++ statements to do the following: (3, 4)
  - a. Set the info of the second node to 52.
  - b. Make current point to the node with info 10.
  - c. Make trail point to the node before temp.
  - d. Make temp point to an empty list.
  - e. Set the value of the node before trail to 36.
  - f. Write a while loop to make current point to the node with info 10.

- 10. Mark each of the following statements as valid or invalid. If a statement is invalid, explain why. (3, 4)
  - a. current = list;
  - b. temp->link->link = nullptr;
  - c. trail->link = 0;
  - d. *temp = last;
  - e. list = 75;
  - f. temp->link->info = 75;
  - g. current->info = trail->link;
  - h. *list = *last;
  - i. current = last;
  - j. cout << trail->link->link->info;

- 11. Write C++ statements to do the following: (3, 4)
  - a. Write a C++ code so that current traverses the entire list.
  - b. Create the node with info 68 and insert it between trail and last.
  - c. Delete the last node of the list and also deallocate the memory occupied by this node. After deleting the node, make last point to the last node of the list and the link of the last node must be nullptr.
  - d. Delete the node with info 10. Also, deallocate the memory occupied by this node.

- 12. What is the output of the following C++ code? (3, 4)

```
while (current != nullptr)
cout << current->info << " ";
current = current->link;
cout << endl;
```

```
while (current != last)
current = current->link;
cout << current->info << " ";
cout << endl;
```

- 13. If the following C++ code is valid, show the output. If it is invalid, explain why. (3, 4)

```
temp = current; //Line 1
current = current->link; //Line 2
current->link = last; //Line 3
trail = current->link; //Line 4
trail = trail->link; //Line 5
cout << current->info << " " //Line 6
<< trail->info << endl;
```

- 14. If the following C++ code is valid, show the output. If it is invalid, explain why. (3, 4)

```
current = temp->link;
trail = list;
temp = list->link;
trail = temp;
temp->link = current->link;
current = trail->link->link;
cout << trail->info << " " << current->info << endl;
```

- 15. Show what is produced by the following C++ code. Assume the node is in the usual info-link form with the info of the type int. (list, trail, and current are pointers of type nodeType). (3, 4)

```
list = new nodeType;
list->info = 28;
trail = new nodeType;
trail->info = 33;
trail->link = list;
list->link = nullptr;
current = new nodeType;
current->info = 62;
trail->link = current;
current->link = list;
list = trail;
current = list->link->link;
trail = current->link;
```

```
cout << list->info << " " << current->info << " " << current->link->info << " " << trail->info << endl;
```

- 16. Show what is produced by the following C++ code. Assume the node is in the usual info-link form with the info of the type int. (list, trail, and current are pointers of type nodeType). (3, 4)

```
current = new nodeType;
current->info = 72;
current->link = nullptr;
trail = current;
current = new nodeType;
current->info = 46;
current->link = trail;
list = current;
current = new nodeType;
current->info = 52;
list->link = current;
current->link = trail;
trail = current;
current = new nodeType;
current->info = 91;
current->link = trail->link;
trail->link = current;
current = list;
while (current != nullptr)
{
    cout << current->info << " ";
    current = current->link;
}
cout << endl;
```

- 17. Assume that the node of a linked list is in the usual info-link form with the info of type int. The following data, as described in parts (a) to (d), is to be inserted into an initially linked list: 72, 43, 8, 12. Suppose that head is a pointer of type nodeType. After the list is created, head should point to the first node of the list. Declare additional variables as you need them. Write the C++ code to create the linked list. After the linked list is created, write a code to print the list. What is the output of your code? (3, 4)
  - a. Insert 72 into an empty linked list.
  - b. Insert 43 before 72.
  - c. Insert 8 at the end of the list.
  - d. Insert 12 after 43.

- 18. Assume that the node of a linked list is in the usual info-link form with the info of type int. (list and ptr are pointers of type nodeType.) The following code creates a linked list:

```
ptr = new nodeType;
ptr->info = 16;
list = new nodeType;
list->info = 25;
list->link = ptr;
ptr = new nodeType;
ptr->info = 12;
ptr->link = nullptr;
list->link->link = ptr;
```

Use the linked list created by this code to answer the following questions. (These questions are independent of each other.) Declare additional pointers if you need them. (3, 4)
  - a. Which pointer points to the first node of the linked list?
  - b. Determine the order of the nodes of the linked list.
  - c. Write a C++ code that creates and inserts a node with info 45 after the node with info 16.
  - d. Write a C++ code that creates and inserts a node with info 58 before the node with info 25. Does this require you to change the value of the pointer that was pointing to the first node of the linked list?
  - e. Write a C++ code that deletes the node with info 25. Does this require you to change the value of the pointer that was pointing to the first node of the linked list?

- 19.
  - a. What does the function begin of the class linkedListType do? (5, 6)
  - b. What does the function end of the class linkedListType do? (5, 6)

- 20. How does the function insertFirst of the class unorderedLinkedList differ from the function insertFirst of the class orderedLinkedList? (7, 8)

- 21. Consider the following C++ statements. (The class unorderedLinkedList is as defined in this chapter.) (6, 8)

```
unorderedLinkedList<int> list;
list.insertFirst(26);
list.insertLast(36);
list.insertLast(15);
list.insertFirst(72);
list.insertLast(48);
list.insertLast(45);
list.insertFirst(88);
list.deleteNode(66);
list.insertFirst(82);
list.deleteNode(15);
list.deleteNode(82);
linkedListIterator<int> it;
for (it = list.begin(); it != list.end(); ++it)
    cout << *it << " ";
cout << endl;
```

What is the output of this program segment?

- 22. Suppose the input is:

45 35 12 83 40 23 11 98 64 120 16 -999
