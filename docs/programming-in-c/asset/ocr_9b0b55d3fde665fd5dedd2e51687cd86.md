```
while (i<=4 && found==0); /*precedence of && is lower*/
if(found==1)
    printf("%d found", x);
else
    printf("%d NOT FOUND", x);
}
```

```
Result of program
Enter the element to be searched
150
150 NOT FOUND
```

The statement do...while is quite suitable for this program. The loop will be executed once without checking the condition, which is quite alright in this case. By chance, if the number to be checked is the first item in the array, then the variable found will become 1, and hence the program will come out of the loop. The same program can be executed with while and for loops.

# EXERCISE

Exercise 1: Write one program with the while loop and one program with the for loop for linear search.

If the number is not found when all the items are compared, then too the program will come out of the loop. The loop will be terminated when found == 1, or i becomes greater than n-1.

# switch STATEMENT

Switch statements allow clear and easy implementation of multi-way decision making. Assuming that a number is received from the keyboard and, depending on the value, we want to carry out some operations, switch statement can be used effectively in this situation. In simpler situations, if...else could be used, and in complex situations, switch can be used. For instance, if we get numbers starting from 1 to 4 and print their values in words, we can use the if...else statement as given in the program below.

```
/*Example E7x12
converts the digits 1-4 in words using if*/
#include <stdio.h>
#include <conio.h>
int main()
{
    int a;
    char ch = 'c';
    while (ch=='c')
    {
        printf("\nEnter a digit 1 to 4\n");
        scanf("%d",&a);
        if(a== 1)
```