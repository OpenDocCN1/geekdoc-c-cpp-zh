```
sum = sum + atoi (argv[i]);
avg = sum / (argc - 1);
printf ("Average = %d", avg);
return 0;
}
```

Write a program to check whether contents of the two files are same by comparing them on a byte-by-byte basis.

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
char ch1,ch2;
FILE *fp,*fq;
char fname1[67],fname2[67];
printf ("Enter File1 name:");
gets (fname1);
printf ("Enter File2 name:");
gets (fname2);
fp = fopen (fname1, "rb");
if (fp == NULL)
{
printf ("Unable to open file\n");
exit (1);
}
fq = fopen (fname2, "rb");
if (fq == NULL)
```