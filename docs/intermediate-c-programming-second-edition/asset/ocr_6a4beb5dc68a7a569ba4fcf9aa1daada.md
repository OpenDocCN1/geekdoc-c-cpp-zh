# # Chapter 4

Pointers

# ## 4.1 Scope

Chapter 2 described several rules about the stack memory. One of those rules was that each function could see only its own frame. This is called *scope*. A new scope is created every time a pair of { and } is used. This could be inside of a function body, for example, an if statement, or a while loop. The following example shows two scopes:

```
void f(int a, int b)
{
// this is a scope, call it X
int i;
for (i = 0; i < a + b; i ++)
{
// this is another scope, call it Y. a, b, i visible here
int j; // j is visible only between the { ... } pair
// some code
}
// j is not visible here
}
```

In the scope marked X (in the comments), a and b are arguments and i is a local variable. Another scope called Y is created inside of X. Variables from the outer scope are still accessible, so scope Y can see a, b, and i. A local variable j is created inside of scope Y and is accessible only inside scope Y, between the { and } of the for loop (lines 8 and 9). Line 11 is in scope X and outside Y; thus, j cannot be seen at line 11.

The following example has three scopes: X, Y, and Z. The arguments a and b in f1 have nothing to do with the arguments of a and b in f2 because they are in different and non-overlapping scopes: f1 is not nested in f2 or vice versa. They are in different frames in the stack memory.

```
void f1(int a, int b)
{
// this is a scope, call it X
int i;
for (i = 0; i < a + b; i ++)
{
// this is another scope, call it Y
int j;
}
}
```