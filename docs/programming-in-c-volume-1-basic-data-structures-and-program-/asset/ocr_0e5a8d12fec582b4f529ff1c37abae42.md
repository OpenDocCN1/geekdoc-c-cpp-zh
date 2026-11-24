"D:\MYWIN32APP\Win32App\Debug\demo.exe"
2+3=5Press any key to continue

Figure 7.57: Tracing by setting breakpoints step 3.

# 7.6.1.2 Stepwise tracing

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