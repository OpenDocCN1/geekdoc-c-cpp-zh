# Example 11: Write a C program to read an English Alphabet through keyboard and
display whether the given Alphabet is in upper case or lower case.

```
#include<stdio.h>
int main()
{
 char s[20];
 int i = 0;
 printf("Enter the Alphabet: ");
 fgets(s,20,stdin);
 if( s[i] >= 'A' & s[i] <= 'Z' )
 {
 printf("A Upper Case Alphabet \n");
 }
 else if (s[i] >= 'a' & s[i] <= 'z' )
 {
 printf("A Lower Case Alphabet \n");
 }
 else
 {
 printf("The entered Value is nor an Alphabet \n");
 }
 return 0;
}
```

# OUTPUT

```
Enter the Alphabet: a
A Lower Case Alphabet
Enter the Alphabet: J
A Upper Case Alphabet
Enter the Alphabet: $
The entered Value is nor an Alphabet
```