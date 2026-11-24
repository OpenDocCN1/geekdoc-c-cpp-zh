There are four types of storage class specifications as given below:

+   - automatic
+   - static
+   - extern
+   - register

We have so far been defining only the data type of the variables, but not the storage class.
We may wonder then, how our programs worked! The programmer has to specify the type when
it is required to operate in a particular manner. If storage class is not specified, the compiler
will assume the type on its own. The storage class is applicable to all types of variables, and is
prefixed to the data type declaration as given below:

```
auto char z;
extern int a, b, c;
static float x;
register char y;
```

The basic characteristics of each storage class are discussed in the following sections:

# Automatic Variables

+   (i) Storage location: Except for register variables, the other three types will be stored in
+   memory.

+   (ii) Scope: Auto variables are declared within a function and are local to the function. This
+   means the value will not be available in other functions.

Any variable declared within a function is interpreted as an auto variable unless a
different type of storage class is specified. Auto variables defined in different functions will
be independent of each other, even if they have the same name. Auto variables are local to the
block in a function. If an auto variable is defined on top of the function after the opening brace,
then it is available for the entire function. If it is defined later in a block after another opening
brace, it will be valid only till the end of the block, i.e., up to the corresponding closing brace.

The following program illustrates the concept.

```
/*Example E11x2*/
/* to demonstrate use of auto variable*/
#include <stdio.h>
int main()
{
auto int x=10;
void f1(int x);
int f2(int x);
{
auto int x =20;
printf("x = %d in the first block\n", x);
x=f2(x);/*20 is passed to f2 and returned value assigned
to x*/
printf("x = %d after the return from f2\n", x);
}
printf("x = %d after the first block\n", x);
```