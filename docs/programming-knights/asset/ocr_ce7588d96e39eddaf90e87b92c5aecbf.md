As we can see in this picture, since help_ptr is still not NULL, our loop continues and we print 1. Finally, help pointer moves to the last node in the list:

![](bbox=[0.244, 0.168, 0.758, 0.252])

Even in this picture, help_ptr is not NULL, so the while loop continues and 7 is printed. If we look at the box for help_ptr->next, we see that it stores NULL, thus, when we move help_ptr one last time, it will point to NULL and the loop will terminate, after printing 3, 1 and 7.

Now, let's look at a function that prints out all of the values in a linked list:

```
void print(struct node *front) {
    while (front != NULL) {
        printf("%d ", front->value);
        front = front->next;
    }
    printf("\\n");
}
```

This code seems to violate the principle of not losing the front of the list. BUT, remember that the function that calls this one (main, perhaps) has a COPY of the front of the list. Let's look at a scenario where my_list is a variable in main and it points to the list we used in the previous example. Now, imagine the function call:

```
print(my_list);
```

from main. Here is the picture of what everything looks like right before the function starts running (after the formal parameter has been set):

![](bbox=[0.244, 0.69, 0.906, 0.782])

Basically, when we pass my_list to the print function, front (since it's a pointer), will point to the same place that my_list does. While front moves in print, my_list in main stays put because the print function does NOT have the ability to change where my_list points. It's fine that we move front in print, because we have no reason to access the front of the list again from print.