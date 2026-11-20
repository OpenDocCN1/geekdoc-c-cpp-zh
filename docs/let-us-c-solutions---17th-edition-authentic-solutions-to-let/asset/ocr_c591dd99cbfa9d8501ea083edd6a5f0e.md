```
printf ("nEnter year (yyyy):");
scanf ("%d", &dt -> year);
if ((dt -> day > 31 || dt -> day < 0) ||
(dt -> month > 12 || dt -> month < 0) ||
(dt -> year > 9999 || dt -> year < 1000))
{
printf ("nImproper date entered");
return (0);
}
else
return (1);
}
```

# CHAPTER EIGHTEEN

# Console Input/Output

[A] What will be the output of the following programs:

(a) #include <stdio.h>

# include <ctype.h>

```
int main()
{
char ch;
ch = getchar();
if (islower (ch))
putchar (toupper (ch));
else
putchar (tolower (ch));
return 0;
```