# 13.1 Questions

2. As with all pointer arithmetic, the value one is scaled to the size of whatever the pointer is pointing at, which in this case is a pointer to a character. The result is that `ptr` is advanced to point at the next element of the array.

3. It is a pointer to a pointer to a pointer to an integer, and is used like this:

![](bbox=[0.242, 0.49, 0.722, 0.61])

The expression ***arg gets the value of the integer.

+   5. a. The address of p.
+      b. The entire value (both fields) of p.
+      c. The value of the x field of p.
+      d. The address of the variable a.
+      e. Illegal, as p is not a pointer to a structure.
+      f. Illegal, as p is not a pointer to a structure.
+      g. The value stored in a, which is the address of p.
+      h. -> has higher precedence than *, so this is the same as *(b->a), which is illegal because b is not a pointer to a structure.
+      i. -> has higher precedence than *, so this is the same as *(b->x), which is illegal because b is not a pointer to a structure.