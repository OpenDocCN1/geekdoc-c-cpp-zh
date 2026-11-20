Program:

```
/* Copy the contents of two files alternatively in a new text file */

#include <stdio.h>

#include <string.h>

int main()
{

FILE *fs1, *fs2, *ft;

char str1[80], str2[80];

char source1[67], source2[67], target[67];

char *ptrch, newl = '\n';

int flag = 0;

puts ("Enter source1 file name.");

gets (source1);

puts ("Enter source2 file name.");

gets (source2);

puts ("Enter target file name.");

gets (target);

fs1 = fopen (source1, "r");

if (fs1 == NULL)

{

puts ("Unable to open source1");

exit (0);

}

fs2 = fopen (source2, "r");

if (fs2 == NULL)
```