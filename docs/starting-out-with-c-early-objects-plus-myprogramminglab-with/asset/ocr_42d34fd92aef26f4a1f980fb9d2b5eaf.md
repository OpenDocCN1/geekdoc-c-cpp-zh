The first call to add passes 2.5 as the argument. Because the list is empty at that time, the code `head = new ListNode(num);` is executed, resulting in the situation depicted in Figure 17-3:

# Figure 17-3

![](bbox=[0.3, 0.21, 0.7, 0.27])

There are no more statements to execute, so control returns to function main. In the second call to add, 7.9 is passed as the argument. The else clause of the if statement will be executed, setting nodePtr to point to the first node of the list, as illustrated in Figure 17-4.

# Figure 17-4

![](bbox=[0.3, 0.42, 0.7, 0.54])

At this point, the pointer nodePtr->next has value NULL, and the while loop terminates. The statement nodePtr->next = new ListNode(num); which follows the loop, is then executed, giving the situation depicted in Figure 17.5. The function then returns.

# Figure 17-5

![](bbox=[0.25, 0.73, 0.75, 0.81])

The value 12.6 is passed on the third call to add. Again, control will flow to the else clause of the if statement because the list is nonempty. The pointer nodePtr will be set to the beginning of the list as shown in Figure 17-6.