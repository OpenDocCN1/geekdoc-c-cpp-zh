This is the converted result for Table 27.1 (b).

aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee
cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc
hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh

This is the converted program:

```
// CH27: testgen.c.
// convert a test case from letter-occurrence pairs to print the letters
// for example, if input is a 23, this program prints a 23 times
#include <stdio.h>
#include <stdlib.h>
#define NUMCHAR 256
int main(int argc, char * * argv)
{
if (argc != 3) { return EXIT_FAILURE; }
FILE * iptr = fopen(argv[1], "r");
if (iptr == NULL) { return EXIT_FAILURE; }
int occur[NUMCHAR] = {0};
char val;
int count;
while (fscanf(iptr, "%c %d\n", & val, & count) == 2)
{
// printf("%c %d\n", val, count);
if (occur[(int) val] != 0)
{
printf("Repeated character %c\n", val);
occur[(int) val] = count;
}
fclose(iptr);
FILE * optr = fopen(argv[2], "w");
int ind;
for (ind = 0; ind < NUMCHAR; ind ++)
{
for (count = 0; count < occur[ind]; count ++)
{
fprintf(optr, "%c", ind);
}
}
fclose(optr);
return EXIT_SUCCESS;
}
```

# 27.4.2 main Function

This is the main function: