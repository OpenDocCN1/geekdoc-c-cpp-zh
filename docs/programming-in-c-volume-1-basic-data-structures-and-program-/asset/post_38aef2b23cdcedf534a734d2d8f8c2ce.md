
"D:\MYWIN32APP\Win32App\Debug\demo.exe"
2+3=5
Press any key to continue

Figure 7.57: Tracing by setting breakpoints step 3.

### 7.6.1.2 Stepwise tracing

We can start stepwise tracing by selecting command Build->Start Debug->Step Into or pressing hotkey F11.

The program will be executed starting from main function as shown in Figure 7.58.

Note that the Build menu will turn into the Debug menu.

```
#include <stdio.h>
int main(void)
{
   int a,b,c;
   a=2;
   b=3;
   c=a+b;
   printf("%d+%d=%d",a,b,c);
   return 0;
}
```

Figure 7.58: Stepwise tracing step 1.

To run the program step by step, we can use command Debug->Step Over or press hotkey F10.

Figure 7.59 shows the second step of stepwise tracing. Upon each press of F10, one statement in the program is executed and the statement indication arrow moves to the next line.

The third step is shown in Figure 7.60, where we inspect related variables in the Watch window. Values of variable b and c are different from what are assigned to them in the program because the assignment statements have not been executed at this time. Hence random values are displayed here instead of the assigned values.

To run a program until a specified location, we can use the command Debug->Run to Cursor or press hotkey Ctrl + F10.

Figure 7.61 shows the fourth step of stepwise tracing.

We first move the cursor to a specific location, for example, the return 0 statement, then press Ctrl + F10 to run the program until the statement before return 0.

![](img/772f8aeccce60322b21dbce7b9119810_334_0.png)

Figure 7.59: Stepwise tracing step 2.

![](img/772f8aeccce60322b21dbce7b9119810_334_1.png)

Figure 7.60: Stepwise tracing step 3.

![](img/772f8aeccce60322b21dbce7b9119810_334_2.png)

Figure 7.61: Stepwise tracing step 4.

The yellow arrow now points to statement return 0. As shown in Figure 7.62, we can inspect values and addresses (variable names prefixed with & sign) of variables, and the console output.

![](img/772f8aeccce60322b21dbce7b9119810_335_0.png)

Figure 7.62: Console window.

Figure 7.63 presents multiple windows. 0x19ff2c is the address of variable a, whose value is shown in Memory window. In Memory window, the leftmost column displays addresses in memory, while the first four columns to its right present contents stored in these addresses in hexadecimal form. The last column is the text representation of memory contents.

![](img/772f8aeccce60322b21dbce7b9119810_335_1.png)

Figure 7.63: Information in multiple windows.

## 7.6.2 Example of debugging

Mr. Brown prepared an assignment for his students, in which they were asked to read a string that ended with a newline and output the string backward. For instance, "ABCD" should be output as "DCBA".

A student emailed his source code to Mr. Brown for help as shown in Figure 7.64. He claimed there was a bug, but he could not find it.

We shall debug the project using the debugging environment in the IDE. Steps of creating a project and a file were introduced in sections 7.1.1 and 7.1.2. In this example, the project is located at D:\MYWIN32APP\ with the name test and the source file name is Debugdemo.

### Problem

Enter a string (less than 80 characters) that ends with newline, output the string backwards. For example, given input "ABCD", the output should be "DCBA".

- Main steps of debugging
- Create a project and a source file
- Format the code (modify in batch, format)
- Compile and check error messages
- Insert/Delete breakpoints and execute with Go
- Output in the console window
- Inspect in Watch and Memory windows
- Modify values in Watch window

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

### 7.6.2.1 Editing the code

After setting up the project, Mr. Brown copied the file attached in the email to the editor in IDE, only to see many "?" in the code as shown in Figure 7.65. Why was this the case? It turned out that programs copied from other files might contain other characters due to using a different encoding. These characters should be eliminated before compilation. To remove all "?" in this example in batch, we can use the Replace command in the menu Edit.

![](img/772f8aeccce60322b21dbce7b9119810_336_0.png)

Figure 7.65: Copied program.

After removing abnormal characters, Mr. Brown noticed that the code was not aligned as required in the coding style. Because adjusting the alignment line by line was tedious, it would be helpful if there were a “one-click align” command. Fortunately, VC6 provides the “Format Selection” command, whose hotkey is Alt + F8. As shown in Figure 7.66, the format of the code can be adjusted with a single click using this command.

![](img/772f8aeccce60322b21dbce7b9119810_337_0.png)

Figure 7.66: Format selected text.

### 7.6.2.2 Compilation

Mr. Brown clicked the compile button on the left end of Build MiniBar to compile the source code currently being opened. Upon the first compilation, a dialog box popped up as shown in Figure 7.67, asking whether he would like to create a project workspace. He selected “Yes.”

The compilation result was shown in the message panel as shown in Figure 7.68. There were 27 errors in total.

He double-clicked the first error, a tiny blue arrow appeared in the editor as shown in Figure 7.69. The error message stated that the size of array str was unknown, which is indeed a bug as the size of an array was necessary.

However, errors still existed after he changed the array size to 8 so he double-clicked on the first error again and the screen was as shown in Figure 7.70. The error message was “unknown character.” However, the print statement seemed correct at a glance. Having no idea what was wrong, the professor had to type in this line again. After careful observation, he noticed that the double quotation marks were incorrect. Both half-width characters and full-width characters were acceptable in the editor, but only half-width punctuation marks were correct in programs.

![](img/772f8aeccce60322b21dbce7b9119810_338_0.png)

Figure 7.67: First compilation.

![](img/772f8aeccce60322b21dbce7b9119810_338_1.png)

Figure 7.68: 27 errors in compilation result.

Mr. Brown recompiled the program after fixing the problem. There were 19 errors this time as shown in Figure 7.71. The number had decreased a lot compared with the initial one.

![](img/772f8aeccce60322b21dbce7b9119810_339_0.png)

Figure 7.69: Compilation error 1.

![](img/772f8aeccce60322b21dbce7b9119810_339_1.png)

Figure 7.70: Compilation error 2.

![](img/772f8aeccce60322b21dbce7b9119810_340_0.png)

Figure 7.71: 19 errors in compilation result.

Double-clicking on the first error again, he found that the error indication arrow was on the line of while statement as shown in Figure 7.72. Having seen the full-width quotation mark error above, Mr. Brown immediately figured out that the single quotation marks were the error. There were multiple occurrences of this error in the program so he fixed them all at once. As shown in Figure 7.73, the number of errors decreased to three after compilation again, which was reduced a lot.

After double-clicking on the first error, the error indication arrow was on the line of the return statement as shown in Figure 7.74. Mr. Brown quickly noticed that it was the full-width semicolon that led to the error. Compilation succeeded after this error was fixed as shown in Figure 7.75.

We can conclude from the above compilation process that the number of errors is often reduced a lot if we recompile after fixing one error. This demonstrates that an error can cause subsequent errors. Hence, we only examine the first error and fix errors one by one when inspecting the compilation result.

### 7.6.2.3 Linking

Mr. Brown clicked the second button in Build MiniBar to link files after compilation succeeded. Debugdemo.exe was generated after linking succeeded as shown in Figure 7.76.
