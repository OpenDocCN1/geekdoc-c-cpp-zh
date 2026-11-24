We can also write pseudo code based on the mathematical model as shown in Figure 1.44. Note that we use indentation and alignment in pseudo code to indicate different levels of logical operations. In this case, the entire no branch is indented.

| Pseudo code description | Program statements description |
|---|---|
| input x | scanf("%d",&x); |
| if then 5<=x<=10 则 y=1000 | if (x>=5 && x<=10) y=1000; |
| else | else |
| if then 5<=x<10 则 y=200x | if (x>=10 && x<50) y=200*x |
| else y=250x | else y=250*; |
| output y | printf("y=%f",y); |

Figure 1.44: Pseudo code of the incentive system.

With the pseudo code, we can write the corresponding code. The syntax is introduced in the chapter “Program Statements,” readers may take them for granted at this stage. In programming, each step of algorithms needs to be implemented by that corresponding code. By comparing flowchart with pseudo code, it is observed that flowcharts are more intuitive and easier to understand. However, it is hard to draw a flowchart. If we draw flowlines at our will, it will be difficult for others to read and modify. On the other hand, pseudo code avoids the use of graphical symbols and has a more compact form. It is easier to write and understand pseudo code. Converting pseudo code into real code is also effortless. Hence, it is now used worldwide to describe algorithms.

# 3 Code implementation

Now we may present the full C code following C grammar and program structure. Readers can run this program in their own environment.

```
#include <stdio.h>
int main(void)
{
int x;
int y;
printf("Please input sales number. ");
scanf("%d", &x);
if (x>=5 && x<10) y=1000;
else
```