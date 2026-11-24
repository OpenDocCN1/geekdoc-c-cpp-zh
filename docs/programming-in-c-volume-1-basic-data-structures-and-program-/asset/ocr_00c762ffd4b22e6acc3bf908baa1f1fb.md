Problem
Enter a string (less than 80 characters) that ends with newline, output the string backwards. For example, given input "ABCD", the output should be "DCBA".

+   Main steps of debugging
+   * Create a project and a source file
+   * Format the code (modify in batch, format)
+   * Compile and check error messages
+   * Insert/Delete breakpoints and execute with Go
+   * Output in the console window
+   * Inspect in Watch and Memory windows
+   * Modify values in Watch window

```
#include<stdio.h>
int main(void)
{
    int j,k,tmp;
    char strr[1];
    printf("input a string:");
    i=0;
    while((strr[i]=getchar())!='\n')
    i++;
    strr[i]='\0';
    k=i-1;
    for(i=0;i<k;i++)
    {
        tmp=strr[i];
        strr[i]=strr[k];
        strr[k]=tmp;
        k--;
    }
    for(i=0;strr[i]!='\0';i++)
    putchar(strr[i]);
}
```

Figure 7.64: Debugging the reversed string program.

# 7.6.2.1 Editing the code

After setting up the project, Mr. Brown copied the file attached in the email to the editor in IDE, only to many "?" in the code as shown in Figure 7.65. Why was this the case? It turned that programs copied from other files might contain other characters due to using a different encoding. These characters should be eliminated before compilation. To remove all "?" in this example in batch, we can use the Replace command in the menu Edit.

![](bbox=[0.106, 0.588, 0.823, 0.863])

Figure 7.65: Copied program.