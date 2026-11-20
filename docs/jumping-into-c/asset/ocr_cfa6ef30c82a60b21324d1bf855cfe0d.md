# Chapter 14 quiz solution

1. Which of the following is the proper keyword to allocate memory in C++?
A. **new**
B. malloc
C. create
D. value

2. Which of the following is the proper keyword to deallocate memory in C++?
A. free
B. **delete**
C. clear
D. remove

3. Which of the following statements is true?
A. Arrays and pointers are the same
B. Arrays cannot be assigned to pointers
C. **Pointers can be treated like an array, but pointers are not arrays**
D. You can use pointers like arrays, but you cannot allocate pointers like arrays

4. What are the final values in x, p_int, and p_p_int in the following code:

```
int x = 0;
int *p_int = &x;
int **p_p_int = &p_int;
*p_int = 12;
**p_p_int = 25;
*p_int = 12;
**p_p_int = 3;
p_p_int = 27;
```

A. x = 0, p_p_int = 27, p_int = 12
B. x = 25, p_p_int = 27, p_int = 12
C. **x = 25, p_p_int = 27, p_int = 3**
D. x = 3, p_p_int = 27, p_int = 12

5. How can you indicate that a pointer has no valid value that it points to?
A. Set it to a negative number
B. **Set it to NULL**
C. Free the memory associated with that pointer
D. Set the pointer to false