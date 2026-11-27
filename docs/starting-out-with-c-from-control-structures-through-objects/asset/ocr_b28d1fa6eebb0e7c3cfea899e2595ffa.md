# 12. Double Merge

Modify the NumberList class shown in this chapter to include a member function named mergeArray. The mergeArray function should take an array of doubles as its first argument, and an integer as its second argument. (The second argument will specify the size of the array being passed into the first argument.) The function should merge the values in the array into the linked list. The value in each element of the array should be inserted (not appended) into the linked list. When the values are inserted, they should be in numerical order. Demonstrate the function with a driver program. When you are satisfied with the function, incorporate it into the LinkedList template.

# 13. Rainfall Statistics Modification #2

Modify the program you wrote for Programming Challenge 9 so that it saves the data in the linked list to a file. Write a second program that reads the data from the file into a linked list and displays it on the screen.

# 14. Overloaded [] Operator

Modify the linked list class that you created in Programming Challenge 1 (or the LinkedList template presented in this chapter) by adding an overloaded [] operator function. This will give the linked list the ability to access nodes using a subscript, like an array. The subscript 0 will reference the first node in the list, the subscript 1 will reference the second node in the list, and so forth. The subscript of the last node will be the number of nodes minus 1. If an invalid subscript is used, the function should throw an exception.

# 15. pop and push Member Functions

The STL list container has member functions named pop_back, pop_front, push_back, and push_front, as described in Table 17-1. Modify the linked list class that you created in Programming Challenge 1 (or the LinkedList template presented in this chapter) by adding your own versions of these member functions.