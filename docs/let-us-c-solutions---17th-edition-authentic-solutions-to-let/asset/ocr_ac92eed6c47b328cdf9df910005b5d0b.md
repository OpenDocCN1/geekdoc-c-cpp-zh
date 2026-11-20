```
{
case (temp <= 20) :
printf("Oooooohhhh! Damn cool! \n");
case (temp > 20 && temp <= 30) :
printf ("Rain rain here again! \n");
case (temp > 30 && temp <= 40) :
printf ("Wish I am on Everest\n");
default :
printf ("Good old nagpur weather\n");
}
return 0;
}
```

Error. Relational operators cannot be used in cases.

```
(c) #include <stdio.h>
int main()
{
float a = 3.5;
switch (a)
{
case 0.5 :
printf("The art of C");
break;
case 1.5 :
printf("The spirit of C\n");
break;
case 2.5 :
```