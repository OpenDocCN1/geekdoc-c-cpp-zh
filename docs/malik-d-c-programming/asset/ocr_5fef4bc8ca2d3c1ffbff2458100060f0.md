c. Delete the last node of the list and also deallocate the memory occupied by this node. After deleting the node, make last point to the last node of the list and the link of the last node must be nullptr.

d. Delete the node with info 10. Also, deallocate the memory occupied by this node.

12. What is the output of the following C++ code? (3, 4)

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

13. If the following C++ code is valid, show the output. If it is invalid, explain why. (3, 4)

```
temp = current; //Line 1
current = current->link; //Line 2
current->link = last; //Line 3
trail = current->link; //Line 4
trail = trail->link; //Line 5
cout << current->info << " " //Line 6
<< trail->info << endl;
```

14. If the following C++ code is valid, show the output. If it is invalid, explain why. (3, 4)

```
current = temp->link;
trail = list;
temp = list->link;
trail = temp;
temp->link = current->link;
current = trail->link->link;
cout << trail->info << " " << current->info << endl;
```

15. Show what is produced by the following C++ code. Assume the node is in the usual info-link form with the info of the type int. (list, trail, and current are pointers of type nodeType). (3, 4)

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