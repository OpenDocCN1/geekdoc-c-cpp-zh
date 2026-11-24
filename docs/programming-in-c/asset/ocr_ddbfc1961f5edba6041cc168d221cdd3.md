# REVIEW QUESTIONS

+   1. Say true or false:
+   (a) String is an array of characters.
+   (b) The programmer has to append NULL character at the end of every string.
+   (c) There cannot be a single-character string.
+   (d) There cannot be a string without a character.
+   (e) Use of standard library functions makes the task of programming harder.
+   (f) String is one of the primitive data types.
+   (g) The library function scanf() is most suitable for receiving strings from keyboard.
+   (h) The printf() function is more suitable for printing multiple strings than the puts() function.
+   (i) The library function strcat() combines two strings.
+   (j) The library function strcmp() copies one string to another.

2. Find the outputs of the programs below and then confirm your findings by executing the same.

```
(a)
#include <stdio.h>
int main()
{
    char s[13]="Victorkumaran";
    int st=7;
    void trunc(char p[13], int q);
    trunc(s, st);
}
void trunc(char a[13], int start)
{
    int k=0;
    for(k=start-1; k<=12; k++)
    printf("%c", a[k]);
}
```

```
(b)
#include <stdio.h>
int main()
{
    char s1[10];
    int i;
    void fun(char c[]);
    printf("Enter characters");
    for(i=0; i<=9; i++)
    {
        scanf("%c",&s1[i]);
    }
    fun(s1);
}
void fun(char c[])
{
    int i;
    for(i=0; i<=9; i++)
    {

```