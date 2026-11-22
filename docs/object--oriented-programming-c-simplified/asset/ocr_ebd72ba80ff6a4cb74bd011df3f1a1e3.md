![](bbox=[0.25, 0.14, 0.75, 0.33])

![](bbox=[0.25, 0.35, 0.75, 0.53])

![](bbox=[0.25, 0.55, 0.75, 0.73])

Only one item can be pushed at a time which is added on top of previous item pushed. In the same way only one, the top most item can be popped back. For keeping track of top item we have a data member top which is initialized to –1 when object of class stack is created. The program is simple. We have taken an array as data member of class of size 10 by the name st which is our stack. When we want to push item into this stack st we increment the top and assign item to st as st [top] = item. After each item is pushed top is incremented. Before pushing an item we have to check first that we have space for new item in the stack.