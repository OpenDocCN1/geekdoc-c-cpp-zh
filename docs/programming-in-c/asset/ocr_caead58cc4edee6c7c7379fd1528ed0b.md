You will see that the program has become much more elegant.

Let us rewrite Algorithm 6.1 by using the logical operators. The revised Algorithm 6.2 is given below:

# ALGORITHM 6.2

+   Step 3 : if (x>y) and (x>z), x is greatest.
+   Step 4 : else if (x<y) and (y>z), y is greatest.
+   Step 5 : else print z is greatest.

The complete program is given in Example E6x4.

```
/*Example E6x4
#This example demonstrates the use of logical operators*/
#include <stdio.h>
int main()
{
int x,y,z;
printf("enter three unequal integers\n");
scanf("%d%d%d", &x, &y, &z);
if ((x>y) && (x>z))
printf("x is greatest\n");
else
{
if((x<y) && (y>z))
printf("y is greatest\n");
else
printf("z is greatest\n");
}
}
```

The output of the program for one set of integers is given below:

```
enter three unequal integers
12 23 78
z is greatest
```

# Conversion of Lower-Case Alphabets to Upper-Case

Let us now write a program to convert a lower-case letter typed into an upper-case letter. For this purpose we have to refer to the ASCII table in Annexure 1.

Let us note the ASCII values for three characters, both upper case and lower case; as given in table 6.1.

# Table 6.1 ASCII values of select characters

| Character | ASCII value | Character | ASCII value |
|---|---|---|---|
| A | 65 | a | 97 |
| P | 80 | p | 112 |
| Z | 90 | z | 122 |