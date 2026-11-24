# Algorithm

+   Step 1: unsigned int var, num;
+   Step 2: unsigned long int factorial = 1;
+   Step 3: var=1;
+   Step 4: Read num
+   Step 5: if(num<=1) factorial=1;
+   else
+   do
+   {
+   factorial = factorial * var ;
+   var = var + 1 ;
+   } while (var <= num);
+   Step 6: print factorial
+   Step 7: End

The program below implements the algorithm. We have used C99 style comments. If it does not work with your compiler, you can use the conventional form of comment.

```
//Example E7x10
//To find factorial using do..while
#include<stdio.h>
int main()
{
unsigned int num, var=1;
unsigned long int factorial=1;
scanf("%u", &num);
if(num<=1) factorial=1;
else
do
{
factorial = factorial * var;
var = var + 1 ;
} while (var <= num);
printf(" factorial of %u=%d", num, factorial);
}
```

We have declared the factorial to be a long integer to handle large numbers. The number for which the factorial is to be found has been declared as unsigned int. Recall that factorial