Let us analyze the program. Two strings str1 and str2 are declared with size 10. Then we get str1. In the for loop, we assign str1 to str2, one character at a time. Finally, we print both the strings.

The result of the program is given below:

```
Result of Example E10x3
Enter a string
Vinayagar
you Entered:
Vinayagar
Copied string is:
Vinayagar
```

We have written a program for copying one string to another. But a library function strcpy() is available for this purpose. Let us write a program for copying a string to another using the library function. The program is given below:

```
/*Example E10x4
String copy using library function*/
#include<stdio.h>
#include<string.h>
int main()
{
char str1[]="Subramaniar", str2[11];
strcpy(str2,str1);
printf("you Entered:\n");
puts(str1);
printf("Copied string is:\n");
puts(str2);
}
```

Look at the declaration statement. We have declared and initialized str1 and declared str2 in one statement. There is no need to give the dimension when we initialize the array as given in the program. The compiler will count the number of elements and add the dimension by itself. Look at the string statement, reproduced below:

```
strcpy (str2, str1) ;
```

Contents of the second named string will be copied to first named string. strcpy() is a library function and it receives two string variables, the first one is the destination string and the last one the source string. Look at the result of execution of the program.

```
Result of Example E10x4
you Entered:
Subramaniar
Copied string is:
Subramaniar
```