```
new_node->previous = last;
last->next = new_node;
last = new_node;
}
```

Inserting an element in the middle of a linked list is a little more difficult, because the node pointers in the two nodes surrounding the new node need to be updated. The function declaration is

```
void List::insert(Iterator iter, string s)
```

That is, a new node containing s is inserted before iter.position (see Figure 6).

Give names to the surrounding nodes. Let before be the node before the insertion location, and let after be the node after that. That is,

```
Node* after = iter->position;
Node* before = after->previous;
```

What happens if after is NULL? After all, it is illegal to apply -> to a NULL pointer. In this situation, you are inserting past the end of the list. Simply call push_back to handle that case separately. Otherwise, you need to insert new_node between before and after:

```
new_node->previous = before; // 1
new_node->next = after; // 2
```

You must also update the nodes from before and after to point to the new node:

```
after->previous = new_node; // 3
before->next = new_node; // If before != NULL // 4
```

![](bbox=[0.18, 0.51, 0.92, 0.9])

# Figure 6 Inserting a Node into a Linked List