The key here is that when insert_front is finished, because my_list was originally NULL, now, the next component of the node storing 7 will be NULL. From this example, we can see exactly how multiple calls to this function will build up the list.

# Insert in Order

The mechanics of inserting an item into the front of a linked list have already been discussed. Now, we must utilize this information to create a function that inserts an item into a linked list in order. The key idea is that we need to use a helper pointer (iter) to iterate through our list. In particular, we need that helper pointer to end up at the node BEFORE where we want to insert our new node. Consider the example below, where we are inserting a node storing 7 into the list shown:

![](bbox=[0.25, 0.36, 0.75, 0.51])

Notice that ultimately, we need to move 5's next pointer to temp. If iter were pointing to 9, we'd have no access to 5's next pointer, so this is exactly where we want iter to point.

From this point, we need to make two changes:

+   (1) Make temp's next point to 9 (this is iter->next)
+   (2) Make iter's next point to 7 (this is temp)

The line of code which takes care of (1) is

```
temp->next = iter->next;
```

![](bbox=[0.25, 0.74, 0.75, 0.92])