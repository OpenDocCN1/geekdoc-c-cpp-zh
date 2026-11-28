The width of a tree is the largest number of nodes at the same level. Demonstrate correctness in a suitable driver program.

# 6. Tree Copy Constructor

Design and implement a copy constructor for the binary search tree created in the preceding programming challenges. Use a driver program to demonstrate correctness.

# 7. Tree Assignment Operator

Design and implement an overloaded assignment operator for the binary search tree created in the preceding programming challenges.

# 8. Employee Tree

Design an `EmployeeInfo` class that holds the following employee information:
Employee ID Number: an integer
Employee Name: a string

Implement a binary tree whose nodes hold an instance of the `EmployeeInfo` class. The nodes should be sorted on the Employee ID number.

Test the binary tree by inserting nodes with the following information.

| Employee ID Number | Name |
|---|---|
| 1021 | John Williams |
| 1057 | Bill Witherspoon |
| 2487 | Jennifer Twain |
| 3769 | Sophia Lancaster |
| 1017 | Debbie Reece |
| 1275 | George McMullen |
| 1899 | Ashley Smith |
| 4218 | Josh Plemmons |

Your program should allow the user to enter an ID number, then search the tree for the number. If the number is found, it should display the employee's name. If the node is not found, it should display a message indicating so.

# 9. Cousins

Building on Program 19-5, write a function that takes a pointer to a `Person` object and produces a list of that person's cousins.