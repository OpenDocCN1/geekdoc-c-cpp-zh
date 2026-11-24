# 3.1.2.4 Usage of memory space

We put data into memory space for storage and further use. Programmers use variable names to access these data. This is called “variable referencing” as shown in Figure 3.8.

![](bbox=[0.17, 0.21, 0.88, 0.29])

Figure 3.8: Variable referencing.

Essentially, a variable is a named block of continuous memory space. We request and name such space by defining variables and use it through variable names. This space is used to store data and the variable type determines its size. Let us see some examples of variables.

| Example 3.2 Checking the three key elements of variables |
| Check the three key elements of variables in a debugger. |

[Analysis]
We first write a simple program with only one variable. Then we trace how space, address, and value change when the variable is defined and initialized.

+   1. Source code

```
01 #include <stdio.h>
02 int main(void)
03 {
04   int a=6; //Define variable a, initialize it as 6
05   printf("%d\n", a); //Display value of a onto screen
06   return 0;
07 }
```

+   2. Tracing and debugging

We define variable a and initialize it to be 6 on line 4. Then we output its value onto the screen on line 5. Here, we reference variable a by using its value.
General methods of tracing and debugging can be found in the chapter “Execution of Programs.”

In the Watch window of the debugger, we notice that the value of a is 6, as shown in Figure 3.9. More details of the debugger are covered in the corresponding chapter: “A” sign is used to obtain the address of a, namely, the memory address of the storage unit. sizeof(a) calculates the size of the space variable a takes up in memory, where the size is measured in bytes. In our case, a takes up 4 bytes. The size of the variables is determined by their types. Variable a is an integer, which takes up 4 bytes in this system.