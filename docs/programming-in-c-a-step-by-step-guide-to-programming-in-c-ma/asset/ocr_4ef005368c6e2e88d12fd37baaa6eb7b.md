```
{
int x=5;
int y;
int *px; /* pointer to an integer */
int *py; /* pointer to an integer */
px=&x; /* assign address of x to px */
y=*px; /* assign value of x to y */
py=&y; /* assign address of y to py */
printf("\nx=%d &x=%u px=%u *px=%d", x, &x, px, *px);
printf("\ny=%d &y=%u py=%u *py=%d", y, &y, py, *py);
}
```

Execute this program and observe the result.

# Self Assessment Questions

+   1.Dereference operator is also known as _______________.
+   2.Pointer is a variable containing address of another variable. (True/False)
+   3.State whether the following statements are correct: (Correct/Incorrect) int a, b;
+   b=&a;
+   4. The contents-of operator * does not merely fetch values through pointers; it can also set values through pointers. (True/False)

# 8.3 Pointers and One-dimensional Arrays

Pointers do not have to point to single variables. They can also point at the cells of an array. For example, we can write