```
case 3 :
if (sub == 1)
printf("Student gets 5 grace marks\n");
else
printf("No grace marks\n");
break;
default :
printf("Wrong class entered\n");
}
return 0;
}
```

# CHAPTER EIGHT

# Functions

[A] Point out the errors, if any, in the following programs:

```
(a) #include <stdio.h>
int addmult (int, int)
int main()
{
int i = 3, j = 4, k, l;
k = addmult (i, j);
l = addmult (i, j);
printf ("%d %d\n", k, l);
return 0;
}
int addmult (int ii, int jj)
{
```