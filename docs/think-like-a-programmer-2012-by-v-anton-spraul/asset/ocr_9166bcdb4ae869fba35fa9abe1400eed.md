![](bbox=[0.23, 0.06, 0.75, 0.13])

Figure 6-5: A list divided into a first node and “the rest of the list”

Again, though, we are not required to picture all the steps of the recursion to make the recursion work. From the point of view of someone writing a recursive function to process a linked list, it can be conceptualized as the first node, which we have to deal with, and the rest of the list, which we don’t and therefore aren’t concerned about. This attitude is shown in Figure 6-6.

![](bbox=[0.55, 0.17, 0.9, 0.26])

Figure 6-6: The list as a programmer using recursion should picture it: a first node and the rest of the list as a nebulous shape to be passed off to the recursive call

With the division of labor fixed, we can say that recursive processing of singly linked lists will proceed according to the following general plan. Given a linked list L and a question Q:

+   1. If L is minimal, we directly assign a default value. Otherwise ...
+   2. Use a recursive call to produce an answer to Q for the “rest of” list L (the list starting with the second node of L).
+   3. Inspect the value in the first node of L.
+   4. Use the results of the previous two steps to answer Q for the whole of L.

As you can see, this is just a straightforward application of the BRI given the practical restrictions on breaking up a linked list. Now let’s apply this blueprint to a specific problem.

# PROBLEM: COUNTING NEGATIVE NUMBERS IN A SINGLY LINKED LIST

Write a recursive function that is given a singly linked list where the data type is integer. The function returns the count of negative numbers in the list.

The question, Q, we want to answer is, how many negative numbers are in the list? Therefore, our plan can be stated as:

+   1. If the list has no nodes, the count is 0 by default. Otherwise ...
+   2. Use a recursive call to count how many negative numbers are in the “rest of” the list.
+   3. See whether the value in the first node of the list is negative.