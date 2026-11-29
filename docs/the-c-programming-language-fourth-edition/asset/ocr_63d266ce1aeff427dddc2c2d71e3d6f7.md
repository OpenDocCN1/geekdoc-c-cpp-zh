```
```c
{
double sq2 = sqrt(2);
/* call undeclared function */
printf("the square root of 2 is %g\n",sq2);
/* call undeclared function */
}
```
```

Complete and consistent use of function declarations (function prototypes) is generally recommended for C. Where that sensible advice is followed, and especially where C compilers provide options to enforce it, C code conforms to the C++ rule. Where undeclared functions are called, you have to know the functions and the rules for C pretty well to know whether you have made a mistake or introduced a portability problem. For example, the previous main() contains at least two errors as a C program.

+   - In C, a function declared without specifying any argument types can take any number of arguments of any type at all.

```
```c
void f();
/* argument types not mentioned */
void g()
{
f(2); /* poor style in C; not C++ */
}
```
```