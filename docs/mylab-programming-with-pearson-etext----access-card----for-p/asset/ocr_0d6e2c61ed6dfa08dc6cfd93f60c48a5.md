# DISPLAY 9.7 A Two-Dimensional Dynamic Array (part 2 of 2)

# Sample Dialogue

Enter the row and column dimensions of the array:
3 4
Enter 3 rows of 4 integers each:
1 2 3 4
5 6 7 8
9 0 1 2
Echoing the two-dimensional array:
1 2 3 4
5 6 7 8
9 0 1 2

# CHAPTER SUMMARY

+   A pointer is a memory address, so a pointer provides a way to indirectly name a variable by naming the address of the variable in the computer's memory.

+   Dynamic variables are variables that are created (and destroyed) while a program is running.

+   Memory for dynamic variables is in a special portion of the computer's memory called the freestore. When a program is finished with a dynamic variable, the memory used by the dynamic variable can be returned to the freestore for reuse; this is done with a delete statement.

+   A dynamic array is an array whose size is determined when the program is running. A dynamic array is implemented as a dynamic variable of an array type.

# Answers to Self-Test Exercises

+   1. A pointer is the memory address of a variable.

+   2. To the unwary, or to the neophyte, this looks like two objects of type pointer to int, that is, int*. Unfortunately, the * binds to the identifier, not to the type (that is, not to the int). The result is that this declaration declares int_ptr1 to be an int pointer, while int_ptr2 is just an ordinary int variable.