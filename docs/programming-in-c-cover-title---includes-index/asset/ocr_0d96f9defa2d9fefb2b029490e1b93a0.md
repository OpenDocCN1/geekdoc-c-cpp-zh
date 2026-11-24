# Explanation:

Suppose variable a gets allocated at the memory address 2000 and variable ptr gets allocated at the memory address 4000. The variable ptr is initialized with the address of variable a. This can be illustrated as:

![](bbox=[0.3, 0.185, 0.7, 0.25])

The arguments of printf functions are evaluated from right to left. So, the expression *ptr++ will be evaluated first and will be interpreted as *(ptr++). Due to post-increment, firstly the value of ptr is used for the evaluation of expression and then the value of ptr will be incremented. The expression evaluates to 10 and the value of ptr becomes 2002. This can be illustrated as:

![](bbox=[0.3, 0.35, 0.7, 0.45])

After evaluation of expression *ptr++, the expression ++*ptr will be evaluated. The expression will be interpreted as ++(*ptr). ptr being pointing to an unallocated memory location, i.e. 2002, the behavior of the operation ++(*ptr) is undefined. It will give a garbage value and in extreme cases, the program may even terminate abnormally.

+   30. If

# Explanation:

Suppose variable a gets allocated at the memory address 2000 and variable ptr gets allocated at the memory address 4000. The variable ptr is initialized with the address of variable a. This can be illustrated as:

![](bbox=[0.3, 0.69, 0.7, 0.75])

The expression ++*ptr will be evaluated first and will be treated as ++(*ptr). This expression makes the value pointed to by the pointer ptr to increment by 1. This can shown as:

![](bbox=[0.3, 0.81, 0.7, 0.87])

After the evaluation of expression ++*ptr, *ptr++ starts evaluation. The expression *ptr++ will be treated as *(ptr++). Being post-incremented, the value of ptr used for the evaluation of expression will be 2000. The expression evaluates to 11 and the value of ptr becomes 2002.