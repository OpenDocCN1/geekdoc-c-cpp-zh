This sort of problem occurs on most machines with a floating-point processor. On the other hand, if you have an old machine that uses software to do the floating-point, you'll probably get the right answer. That's because, in general, software floating-point uses only enough bits to do the work.

To fix the program, we need to turn the main loop into:

```
while (1)
{
// Volatile keeps the optimizer from
// putting the result in a register
volatile float result;

result = number1 + number2;
if (result == number1)
break;
```

**Answer 74:** The problem is that the words are stored in the input file in alphabetical order and the tree is unbalanced. Thus, when words are inserted the following data structure is built up:

![](bbox=[0.126, 0.423, 0.476, 0.753])

The result is that we have a linked list, not a tree. Words are added to the end of the linked list (expensive), and lookups are done by linear search (also expensive).

A balanced binary tree would solve this problem.

**Answer 75:** The problem is that we have in our code the statement:

```
an_array = an_array;
```