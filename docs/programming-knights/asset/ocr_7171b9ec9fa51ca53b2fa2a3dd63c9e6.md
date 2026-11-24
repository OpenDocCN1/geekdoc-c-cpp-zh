At this snapshot in time, our picture is as follows:

![](bbox=[0.25, 0.14, 0.9, 0.31])

Now, when we compare iter->next->data to num, we see that they are equal and exit the while loop. Next, we check to see if iter->next is NULL. It's not. This means the node after the one iter is pointing to does exist and should be deleted. We enter the if statement and set up the pointer temp:

![](bbox=[0.25, 0.45, 0.9, 0.61])

At this point, note that temp->next is NULL. Thus, iter->next will be set to NULL in the next line:

![](bbox=[0.25, 0.71, 0.9, 0.87])