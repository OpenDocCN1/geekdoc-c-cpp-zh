So, the expression

*stPtr->testScores

is the same as

(*stPtr).testScores

The awkwardness of this last expression shows the necessity of the -> operator. Table 3 lists some expressions using the *, ->, and . operators and describes what each references.

| Expression | Description |
|---|---|
| s->m | s is a structure pointer and m is a member. This expression accesses the m member of the structure pointed to by s. |
| *a.p | a is a structure variable and p, a pointer, is a member. This expression dereferences the value pointed to by p. |
| (*s).m | s is a structure pointer and m is a member. The * operator dereferences s, causing the expression to access the m member of the structure pointed to by s. This expression is the same as s->m. |
| *s->p | s is a structure pointer and p, a pointer, is a member of the structure pointed to by s. This expression accesses the value pointed to by p. (The -> operator dereferences s and the * operator dereferences p.) |
| *(*s).p | s is a structure pointer and p, a pointer, is a member of the structure pointed to by s. This expression accesses the value pointed to by p. (*s) dereferences s and the outermost * operator dereferences p. The expression *s->p is equivalent. |

# Checkpoint

Assume the following structure declaration exists for Questions 11–15:

```
struct Rectangle
{
 int length;
 int width;
};
```

+   11. Write a function that accepts a Rectangle structure as its argument and displays the structure’s contents on the screen.
+   
+   12. Write a function that uses a Rectangle structure reference variable as its parameter and stores the user’s input in the structure’s members.
+   
+   13. Write a function that returns a Rectangle structure. The function should store the user’s input in the members of the structure before returning it.
+   
+   14. Write the definition of a pointer to a Rectangle structure.