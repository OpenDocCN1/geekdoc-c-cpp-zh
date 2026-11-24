Once we get past this part of the function, we are guaranteed that the list has at least two nodes in it. Our strategy is as follows:

+   1) Store a "previous" item.
+   2) Iterate through our list to see if the current item is less than the previous one.
+   3) If it is, we immediately know that the list isn't in order and can return 0 to indicate that.
+   4) Reset the previous value to be the current otherwise.
+   5) If we have iterated through the whole list without finding any problems, the list is in order.

Here is the code:

```
int inorder(struct node *front) {
    // Lists of size 0 or 1 are automatically in order.
    if (front == NULL || front->next == NULL)
        return 1;

    // Set up the previous value.
    int previous = front->data;

    // Set up front to start at the second node.
    front = front->next;

    // Go through the whole list.
    while (front != NULL) {
        // Found a pair that is out of order, return false!
        if (front->data < previous)
            return 0;

        // Update previous and then front.
        previous = front->data;
        front = front->next;
    }

    // If no discrepancy was found, the list was sorted.
    return 1;
}
```