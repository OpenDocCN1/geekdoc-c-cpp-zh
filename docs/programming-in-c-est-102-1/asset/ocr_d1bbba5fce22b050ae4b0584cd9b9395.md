```
fclose(fptr);
return 0;
}
```

# OUTPUT

Will create a ecc.dat file and fill store he following

```
n1: 1 n2: 5 n3: 6 n1: 2 n2: 10 n3: 12 n1: 3 n2: 15 n3: 18 n1: 4 n2: 20 n3: 24
```

# 5.2.3.2 Reading from a binary file

Function fread() also take 4 arguments similar to the fwrite() function as above.

The Syntax is:

```
fread(addressData, sizeData, numbersData, pointerToFile)
```

# Example 32: Demonstrates Reading from a binary file

```
#include <stdio.h>
struct threeNum
{
int n1, n2, n3;
};
int main()
{
int n;
struct threeNum num;
FILE *fptr;
if ((fptr = fopen("ece5.dat","rb")) == NULL)
{
printf("Error! opening file");
}
for(n = 1; n < 5; n++)
{
fread(&num, sizeof(struct threeNum), 1, fptr);
printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
}
fclose(fptr);
return 0;
}
```