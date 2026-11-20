```
return 0;
}
Output:
10 will be printed indefinitely.
```

```
(f) #include <stdio.h>
int main()
{
float x = 1.1;
while (x == 1.1)
{
printf ("%fn", x);
x = x - 0.1;
}
return 0;
}
```

Output:
No output. Since a float variable is compared with double constant, condition will not satisfy.

# [B] Attempt the following questions:

(a) Write a program to print all the ASCII values and their equivalent characters using a while loop. The ASCII values vary from 0 to 255.

# Program:

```
/* Print ASCII values and their corresponding characters */
#include <stdio.h>
int main()
{
int i = 0;
```