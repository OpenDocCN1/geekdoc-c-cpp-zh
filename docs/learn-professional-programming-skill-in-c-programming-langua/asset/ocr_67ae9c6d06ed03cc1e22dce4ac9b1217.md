# Program # 19

Write a program that creates a file using the creat() and creatnew() functions.

# Program

```
By using creat Function
#include <sys\stat.h>
#include <io.h>
#include<stdio.h>
#include<iostream.h>
void main()
{
int handle;
handle = creat("C:\\test.txt", S_IREAD | S_IWRITE);
if(handle != -1)
cout<<"File has successfully created";
else
perror("File creation error");
}
Now using the creatnew Function
//include header files
void main()
{
int handle;
handle = creatnew("c:\\test.txt", FA_RDONLY);
if(handle == -1)
perror("Error");
else
cout<<"File has successfully created";
}
```

The function perror is a built-in function that is used to print the system error messages. This function is declared in the header file “STDIO.H”.