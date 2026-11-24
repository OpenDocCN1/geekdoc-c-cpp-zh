+   (i) They can have a name optionally, such as *uname*.

+   (ii) They can contain members of varying data types.

+   (iii) The declarations end with a semicolon.

+   (iv) Union members can be accessed in the same way as structure members, as given below:
+   union_name.member or union_pointer -> member

+   (v) A union can be assigned to another union such as
+   un2 = un1;

where the structure of un1 along with its members are copied to un2.

However, the difference is:

+   (i) The memory size of the structure variable is the sum of the sizes of its members,
+   whereas in union it is the largest size of its members.

+   (ii) It is the programmer's responsibility to keep track of which type is currently in use
+   unlike in structure where no member is lost.

+   (iii) In structures all members can be initialized whereas a union can only be initialized
+   with a value of the type of its first member.

A program using union to store either an int value or float value is given below:

```
/* Example E15x1: Demonstrate union */
#include <stdio.h>
#include <conio.h>
union sel
{ int n;
 float f;
};
int main()
{
 union sel ml;
 void printval(union sel *ml,char type);
 char type ='p';
 char cont ="y';
 while(cont=='y')
 {
 printf("\nWant to enter Integer Or Float (i/f) :");
 type=getche();
 if(type=='i')
 {
 printf("\nEnter Integer Value :");
 scanf("%d",&ml.n);
 }
 else
 {
 printf("\nEnter Float Value :");
 scanf("%f",&ml.f);
 }
 printval(&ml,type);
 printf("\nWant to continue- enter (y/n) :");
```