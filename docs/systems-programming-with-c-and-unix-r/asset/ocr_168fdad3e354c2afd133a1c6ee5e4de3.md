few lines of code and notice the problem. At line 19, the code reads if (choice = 1) instead of if (choice == 1). The wrong code actually changes the value of choice to 1 every time it executes.

This is a simple example because the program is short. However, the important idea is to use the debugger to pause execution near where a problem is occurring, and then to step through the code in question. As a program increases in length, this technique becomes increasingly useful.

# 1.3.4 Loop Behaving Incorrectly

The logic inside a loop can be complicated to the point that it is impossible to mentally outline every possible case through every iteration. If such a loop is behaving incorrectly, a debugger can be used to observe the loop, pausing to examine the variables controlling the logic at each iteration. This can be useful not only for finding errors but also in correcting any problems with the logic inside the loop. For example, consider the following code:

```
#include <stdio.h>

main()
{
    char   word[80];
    int    i,j;

    printf("Enter any word: ");
    scanf("%s",word);
    i=0;
    while (word[i] != '\0')
    {
        if (word[i] == word[i+1])
        {
            j=1;
            while (word[i] == word[i+j])
            {
                j++;
                printf("%d consecutive %c\n",j,word[i]);
            }
            i++;
        }
    }
}
```

This program is supposed to search the word given by the user for consecutive occurrences of any letter, and report them. Compiling and executing, it works correctly on the first test: