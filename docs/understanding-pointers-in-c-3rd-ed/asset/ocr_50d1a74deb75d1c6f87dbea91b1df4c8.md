```
temp -> link = 'q' ;
```

Lastly, this new node must be made the first node in the list. This has been attained through the statement

```
*q = temp ;
```

The addafter( ) function permits us to add a new node after a specified number of node in the linked list.

To begin with, through a loop we skip the desired number of nodes after which a new node is to be added. Suppose we wish to add a new node containing data as 99 after the 3rd node in the list. The position of pointers once the control reaches outside the for loop is shown in the Figure 4.10(a). Now space is allocated for the node to be inserted and 99 is stored in the data part of it. All that remains to be done is readjustment of links such that 99 goes in between 3 and 4. This is achieved through the statements

```
r -> link = temp -> link ;
temp -> link = r ;
```

The first statement makes link part of node containing 99 to point to the node containing 4. The second statement ensures that the link part of node containing 3 points to the node containing 99. On execution of the second statement the earlier link between 3 and 4 is severed. So now 3 no longer points to 4, it points to 99.

The display( ) and count( ) functions are straight forward. I leave them for you to understand.

That brings us to the last function in the program i.e. delete( ). In this function through the while loop, we have traversed through the entire linked list, checking at each node, whether it is the node to be deleted. If so, we have checked if the node being deleted is the first node in the linked list. If it is so, we have simply shifted p

(which is same as *q) to the next node and then deleted the earlier node.

If the node to be deleted is an intermediate node, then the position of various pointers and links before and after the deletion is shown in Figure 4.9.

![](bbox=[0.52, 0.24, 0.98, 0.78])

# Figure 4.9

The addafter( ) function permits us to add a new node after a specified number of node in the linked list.

To begin with, through a loop we skip the desired number of nodes after which a new node is to be added. Suppose we wish to add a new node containing data as 99 after the 3rd node in the list. The