# Program 17-8 (continued)

```
{
    NumberList2 list;
    double number;
    list.add(23);
    list.add(17);
    list.add(59);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    cout << "Enter a number to add: ";
    cin >> number;
    list.add(number);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    cout << "Enter a number to remove: ";
    cin >> number;
    list.remove(number);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    return 0;
}
```

# Program Output with Example Input Shown in Bold

The members of the list are: 23 17 59
Enter a number to add: 89
The members of the list are: 23 17 59 89
Enter a number to remove: 17
The members of the list are: 23 59 89

# 17.5 Variations of the Linked List

CONCEPT: There are many ways to link dynamically allocated data structures together. Two variations of the linked list are the doubly linked list and the circular linked list.

The linked list examples that we have discussed are singly linked lists: Each node is linked to a single other node. A variation of this is the doubly linked list. In this type of list, each node points not only to the next node, but also to the previous one. This is illustrated in Figure 17-14.

# Figure 17-14

![](bbox=[0.16, 0.86, 0.84, 0.96])