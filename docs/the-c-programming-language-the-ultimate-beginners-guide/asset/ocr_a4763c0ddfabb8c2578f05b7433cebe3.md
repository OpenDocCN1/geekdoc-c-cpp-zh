You can better observe how the nested loops execute in the output. First, loop $A$—the outer loop—executes. Then, the inner loop outputs the values 0 through 9. It is then follow by loop $B$, which also outputs 0 through 9, and so forth. Take a look at the code below:

```
```c
#include <stdio.h>

int main()
{
    char ch, t;

    printf("Type a letter 'a' to 'z': ");
    scanf("%c", &ch);

    for(t='a';t<='z';t++)
    {
        putchar(t);
    }
    putchar('\n');

    return(0);
}
```
```

Input is prompted and then the alphabet is displayed. What we'd like you to think about doing is how to stop the loop when the letter input is equal to variable $t$ in the loop. You don't need to change the four statements to make that happen. Instead, you need to put statements within the loop that would bust out of the loop when the character is input.

The key is to use an *if* test and follow that with a *break* statement. Take a look at the solution below:

```
```c
#include <stdio.h>

int main()
{
    char ch, t;

    printf("Type a letter 'a' to 'z': ");
    scanf("%c", &ch);

    for(t='a';t<='z';t++)
    {
        putchar(t);
        if( t == ch )
            break;
    }
    putchar('\n');
```
```