[Analysis]
When using scanf to read character sequences, we should note that a single scanf cannot read the entire sequence if there are spaces in it.
The input in this example is helloWorld. Because %s stops reading at spaces, only hello is stored into array str while world is not. Note how it is different from using gets function to read strings.

**Think and discuss** How to find errors in scanf input quickly?
We have seen in these examples that data are often read incorrectly when reading input with scanf. Is it possible to find errors without tracing in debuggers or printing out all input?

**Discussion.** In fact, scanf function provides a mechanism to check the correctness of input arguments. Basically, it can tell its caller the number of correct inputs. If all inputs are wrong, scanf will return 0. If we press Ctrl+z to exit, scanf will return -1 (which is character literal EOF).

The function signature of scanf is as follows:

```
int scanf(format control sequence, address 1, address 2, ... address n);
```

A test program is given in the following example.

**Example 4.15 Return value of scanf function**
Examine the correctness of input data using the return value of scanf function.

[Analysis]
1. Test program
We use an integer count to store the return value of scanf. The program is as follows:
#include <stdio.h>
int main(void)
{
    int a, b, c;
    int count;
    printf("Enter values of a, b and c, separated by space\n");
    count=scanf("%d%d%d", &a, &b, &c);
    printf("a=%d,b=%d,c=%d,count=%d\n", a, b, c, count);
    return 0;
}