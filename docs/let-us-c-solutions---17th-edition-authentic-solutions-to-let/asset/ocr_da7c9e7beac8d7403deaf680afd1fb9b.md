```
}
for (i = 0; i < 10; i++)
printf("%d %d %d\n", dt[i].day, dt[i].month, dt[i].year);
return 0;
}
```

(b) Write a program to read and store information about insurance policy holder. The information contains details like gender, whether the holder is minor/major, policy name and duration of the policy. Make use of bit-fields to store this information.

Program:

```
/* To store information about insurance policy holder */
#include <stdio.h>
#include <string.h>
int main()
{
struct policy_holder
{
unsigned gender : 1; // 0-Male, 1-Female
unsigned status : 1; // 0-Minor, 1-Major
char name[20];
unsigned dr : 5;
};
struct policy_holder h;
int g, s, d;
char n[20];
printf("\nEnter gender (0-Male, 1-Female):");
scanf("%d", &g);
```