# FIGURE 12.5 Storage Classes auto and extern as Previously Seen

```
void
fun_one (int arg_one, int arg_two)
{
    int one_local;
    . . .
}

int
fun_two (int a2_one, int a2_two)
{
    int local_var;
    . . .
}

int
main (void)
{
    int num;
    . . .
}
```

global variable a variable that may be accessed by many functions in a program

begins with the keyword extern in the file prior to the first reference. Such a variable can be made accessible to all functions in a program and is therefore sometimes called a **global variable**. Figure 12.6 shows the declaration at the top level of int variable global_var_x of storage class extern in file eg1.c and an extern statement in eg2.c that makes the global variable accessible throughout this file as well. Only the defining declaration, the one in eg1.c, allocates space for global_var_x. A declaration beginning with the keyword extern allocates no memory; it simply provides information for the compiler.

Although there are applications in which global variables are unavoidable, such unrestricted access to a variable is generally regarded as detrimental to a program's readability and maintainability. Global access conflicts with the principle

# FIGURE 12.6 Declaration of a Global Variable

```
/* eg1.c */
int global_var_x;
void afun(int n)
. . .
```

```
/* eg2.c */
extern int global_var_x;
int bfun(int p)
. . .
```