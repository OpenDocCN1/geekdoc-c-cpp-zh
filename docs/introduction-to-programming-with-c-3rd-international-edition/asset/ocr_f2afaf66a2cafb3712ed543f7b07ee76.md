11.40 Use the Person class in Check Point 11.34 to demonstrate why a deep copy is needed. Supply a customized constructor that performs a deep copy for the children array.

# KEY TERMS

| address operator (&) 432 | freestore 451 |
| :--- | :--- |
| arrow operator (->) 454 | heap 451 |
| constant pointer 438 | indirection operator 434 |
| copy constructor 462 | memory leak 452 |
| dangling pointer 452 | new operator 449 |
| deep copy 463 | pointer 442 |
| delete operator 452 | pointer-based string 442 |
| dereference operator (*) 434 | shallow copy 463 |
| destructor 456 | this keyword 455 |

# CHAPTER SUMMARY

+   1. Pointers are variables that store the memory address of other variables.
+   
+   2. The declaration
+   
+   int* pCount;
+   
+   declares pCount to be a pointer that can point to an int variable.
+   
+   3. The ampersand (&) symbol is called the address operator when placed in front of a variable. It is a unary operator that returns the address of the variable.
+   
+   4. A pointer variable is declared with a type such as int or double. You have to assign it with the address of the variable of the same type.
+   
+   5. Like a local variable, a local pointer is assigned an arbitrary value if you don't initialize it.
+   
+   6. A pointer may be initialized to NULL (same as 0), which is a special value for a pointer to indicate that the pointer points to nothing.
+   
+   7. The asterisk (*) placed before a pointer is known as the indirection operator or dereference operator (dereference means indirect reference).
+   
+   8. When a pointer is dereferenced, the value at the address stored in the pointer is retrieved.
+   
+   9. The const keyword can be used to declare constant pointer and constant data.
+   
+   10. An array name is actually a constant pointer that points to the starting address of the array.
+   
+   11. You can access array elements using pointers or via index.