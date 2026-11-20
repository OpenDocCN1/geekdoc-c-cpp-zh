+   - If the student gets first class and the number of subjects he failed in is greater than 3, then he does not get any grace. Otherwise the grace is of 5 marks per subject.

+   - If the student gets second class and the number of subjects he failed in is greater than 2, then he does not get any grace. Otherwise the grace is of 4 marks per subject.

+   - If the student gets third class and the number of subjects he failed in is greater than 1, then he does not get any grace. Otherwise the grace is of 5 marks.

Program:

/* Determine the grace marks obtained by student */

```
include <stdio.h>
int main()
{
int c, sub;
printf("nEnter the class and number of subjects failed.");
scanf("%d %d", &c, &sub);
switch (c)
{
case 1 :
if (sub <= 3)
printf("Student gets total of %d grace marksn", 5 * sub);
else
printf("No grace marksn"); break;
case 2 :
if (sub <= 2)
printf("Student gets total of %d grace marksn", 4 * sub);
else
printf("No grace marksn");
break;
```