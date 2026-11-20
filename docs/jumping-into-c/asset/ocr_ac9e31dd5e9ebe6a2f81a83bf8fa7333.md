+   A. This isn't allowed
+   B. Because the compiler is able to figure out that you don't actually need the memory for self-referencing items
+   C. Because the type is a pointer, you only need enough space to hold a single pointer; the memory for the actual next node is allocated later
+   D. This is allowed so long as you do not actually assign p_next to point to another structure

+   5. Why is it important to have a NULL at the end of the linked list?
+   A. It's the only way to indicate where the list ends
+   B. It prevents the code from using uninitialized memory
+   C. It is a debugging aid—if you try to go too far down the list, the program will crash
+   D. If we don't store a NULL, then the list will need infinite memory because of the self-reference

+   6. How are arrays and linked lists similar?
+   A. Both allow you to quickly add new elements in the middle of your current list
+   B. Both allow you to store data sequentially and sequentially access that data
+   C. Both arrays and linked lists can easily grow larger by incrementally adding elements
+   D. Both provide fast access to every element in the list

(View solution on page 364)

# Practice problems

+   1. Write a program to remove an element from a linked list; the remove function should take just the element to be removed. Is this function easy to write—and will it be fast? Could this be made easier or faster by adding an additional pointer to the list?35
+   2. Write a program that adds elements to a linked list in sorted order, rather than at the beginning.
+   3. Write a program to find an element in a linked list by name.
+   4. Implement a two player tic-tac-toe game. First use a linked list to represent the board. Then use an array. Which is easier? Why?