# # PITFALL Losing Nodes

You might be tempted to write the function definition for head_insert (Display 13.4) using the pointer variable head to construct the new node, instead of using the local pointer variable temp_ptr. If you were to try, you might start the function as follows:

```
head = new Node;
head->data = the_number;
```

At this point the new node is constructed, contains the correct data, and is pointed to by the pointer head, all as it is supposed to be. All that is left to do is to attach the rest of the list to this node by setting the pointer member given below so that it points to what was formerly the first node of the list:

```
head->link
```

Display 13.5 shows the situation when the new data value is 12. That illustration reveals the problem. If you were to proceed in this way, there would be nothing pointing to the node containing 15. Since there is no named pointer pointing to it (or to a chain of pointers ending with that node), there is no way the program can reference this node. The node below this node is also lost. A program cannot make a pointer point to either of these nodes, nor can it access the data in these nodes, nor can it do anything else to the nodes. It simply has no way to refer to the nodes.

Such a situation ties up memory for the duration of the program. A program that loses nodes is sometimes said to have a “memory leak.” A significant memory leak can result in the program running out of memory, causing abnormal termination. Worse, a memory leak (lost nodes) in an ordinary user’s program can cause the operating system to crash. To avoid such lost nodes, the program must always keep some pointer pointing to the head of the list, usually the pointer variable like head.

# ## DISPLAY 13.5 Lost Nodes

![](bbox=[0.38, 0.68, 0.8, 0.95])