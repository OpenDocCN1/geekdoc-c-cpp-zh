+   - a. num_list
+   - b. den_list
+   - c. i
+   - d. fracp
+   - e. inp
+   - f. nump
+   - g. denom
+   - h. slash
+   - i. status

```
#include <stdio.h>
#define SIZE 15
int fscan_frac(FILE *inp, int *nump, int *denom);

int
main(void)
{
 int num_list[SIZE], den_list[SIZE], i;
 FILE *fracp;

 fracp = fopen("fracfile.txt", "r");

 for (i = 0; i < SIZE; ++i)
   fscan_frac(fracp, &num_list[i], &den_list[i]);
   . . .
}

int
fscan_frac(FILE *inp, int *nump, int *denom)
{
 char slash;
 int status;

 status = fscanf(inp, "%d %c%d", nump, &slash, denom);
 if (status == 3 && slash == '/')
   status = 1;
 else if (status != EOF)
   status = 0;

 return (status);
}
```

2. In Fig. 5.19 on p. 302, the prototype of the iterative approximation function bisect was declared:
double bisect(double x_left, double x_right, double epsilon,
              double f(double farg));

Write an alternative prototype that shows explicitly that parameter f is a function pointer.