# Experiment 17: Read a string (word), store it in an array and obtain its reverse by using a user defined function.

```
/*Read a string (word), store it in an array and obtain its reverse by using a user defined function*/
#include <stdio.h>
#include <string.h>
void revstringI(char Str[]);
int main()
{
 char str[100];
 printf("Enter the string: ");
 fgets(str,100,stdin);
 revstringI(str);
 return 0;
}
void revstringI(char Str[])
{
 char revstr[100];
 int i,j,length;
 j = 0;
 length = strlen(Str);
 for (i = length - 1; i >= 0; i--)
 {
 revstr[j] = Str[i];
 j++;
 revstr[j] = '\0';
 }
 printf("Reversed String is : %s\n", revstr);
}
```

OUTPUT
Enter the string: Hai everyone welcome to SBCE
Reversed String is :
ECBS ot emoclew enoyreve iaH