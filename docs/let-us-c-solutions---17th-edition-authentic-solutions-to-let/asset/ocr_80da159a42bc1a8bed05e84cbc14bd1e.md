```
printf ("See through C\n");
break;
case 3.5 :
printf ("Simply C\n");
}
return 0;
}
Error. Floats cannot be used in cases.
```

```
(d) #include <stdio.h>
int main()
{
int a = 3, b = 4, c;
c = b - a;
switch (c)
{
case 1 || 2 :
printf ("God give me a chance to change things\n");
break;
case a || b :
printf ("God give me chance to run my shown\n");
break;
}
return 0;
}
Error. A case needs a constant expression. Logical operators cannot be used in cases.
```

[C] Write a program which to find the grace marks for a student using switch . The user should enter the class obtained by the student and the number of subjects he has failed in. Use the following logic: