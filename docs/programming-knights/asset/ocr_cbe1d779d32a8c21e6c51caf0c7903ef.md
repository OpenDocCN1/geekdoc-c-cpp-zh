After line 5:

![](bbox=[0.465, 0.135, 0.642, 0.215])

Let's say, for whatever reason, at this point we no longer need to access the value pointed to by ptrY. After line 6 our picture looks like this:

![](bbox=[0.465, 0.29, 0.642, 0.36])

After line 7:

![](bbox=[0.465, 0.415, 0.642, 0.485])

After line 8 (notice that we could have used either ptrX or ptrY to change the value in the int that was dynamically allocated):

![](bbox=[0.465, 0.555, 0.642, 0.625])

After line 9, neither pointer is pointing to anything. Notice that each malloc corresponded to a free, though both mallocs were done through ptrX while both frees were through ptrY.

# 17.2 Linked List: Definition

# Motivation

To store many pieces of data, we've used an array. However, the limitation of an array is that the size of it needs to be known beforehand. Sometimes, the amount of data that a program might have to deal with is highly variable. (For example, we might read in as few as 10 records, or as many as 200,000.) In these situations, one