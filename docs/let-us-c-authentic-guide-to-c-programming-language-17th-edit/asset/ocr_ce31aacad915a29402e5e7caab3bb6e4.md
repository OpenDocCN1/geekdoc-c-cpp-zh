```
void increment( void )
{
static int i = 1;
int j = 1;
i = i + 1;
j = j + 1;
printf( "%d %d\n", i, j );
}
```

Here is the output of the program...

```
2 1
2 1
2 1
```

No matter how many times we call increment(), i is initialized to 1 every time, whereas j is initialized to 1 only during the first call to increment(). When control returns from increment(), the variable i dies, whereas j being static, continues to live with its latest value. j dies only when execution of the program comes to an end.

# External Storage Class

The features of an external storage class variable are as follows:

+   - Storage: Memory.
+   - Default value: Zero.
+   - Scope: Global.
+   - Life: As long as the program's execution doesn't come to an end.

External variables differ from those we have already discussed in that their scope is global, not local. External variables are declared outside all functions, and are available to all functions that care to use them. Here is an example to illustrate this fact.

```
# include <stdio.h>
int i;
void increment( );
void decrement( );
int main( )
{
printf( "\n%d %d", i, i );
```