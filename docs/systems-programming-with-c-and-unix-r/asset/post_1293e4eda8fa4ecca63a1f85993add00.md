
for (x=10; x>=0; x--)
    y=y/x;
    printf("%d\n", y);
}

At the shell, we compile and execute the program, only to find that it crashes:

```
ahoover@video> gcc -o crash1 crash1.c
ahoover@video> crash1
Floating exception (core dumped)
ahoover@video>
```

The error message “Floating exception” gives only a limited idea of what went wrong, and almost no idea of where it went wrong. The system has created a core dump file to help the programmer. It contains a snapshot of the contents of memory and other information about the system right at the moment that the program crashed. However, core dump files are usually large, containing far more than is needed for common debugging. Typically, core dump files are used only in advanced system programming problems.

A naive programmer might open up the C code file and begin studying the code, looking for possible sources of error. In a program as small as our example, this might even work. However, using a debugger is far simpler and will save a great deal of time. The idea is to run the program in the debugger until it crashes, and at that point look at what happened:

```
ahoover@video> gcc -g -o crash1 crash1.c
ahoover@video> gdb crash1
(gdb) run
Starting program: /home/ahoover/crash1
Program received signal SIGFPE, Arithmetic exception.
0x0804848b in main () at crash1.c:10
10 y=y/x;
(gdb) display x
1: x = 0
(gdb)
```

The debugger tells us that the program crashed at line 10, and shows us the line of code at line 10. Looking at that line, it is easy to see that not many things could have gone wrong. Something must be wrong with either the value of y or x. The most likely scenario is that the value of x is zero, and that the program is therefore attempting to divide by zero. We can test this by asking the debugger to display the value of x:

As we suspected, x has a value of zero. Now we can review the code to determine whether this was intended or whether we have an implementation error. For example, we might not have intended the loop to run until x>=0, and instead intended it to run until x>0.

Dividing by zero is not the only thing that can cause a program to crash. Perhaps the most common error resulting in a crash occurs when using arrays or pointers. For example, suppose the following code is stored in a file called crash2.c:

```
#include <stdio.h>
main()
{
    int x,y,z[3];
    y=54389;
    for (x=10; x>=1; x--)
        z[y]=y/x;
    printf("%d\n",z[0]);
}
```

When we compile and execute this code, the program crashes:

```
ahoover@video> gcc -o crash2 crash2.c
ahoover@video> crash2
Segmentation fault (core dumped)
ahoover@video>
```

Using the debugger, we run the program until it crashes to find out where the problem occurred:

```
ahoover@video> gcc -g -o crash2 crash2.c
ahoover@video> gdb crash2
(gdb) run
Starting program: /home/ahoover/crash2
Program received signal SIGSEGV, Segmentation fault.
0x80484a2 in main () at crash2.c:10
10 z[y]=y/x;
(gdb)
```

A “segmentation fault” is usually a bad memory access; in other words, the program has tried to access a memory location that does not belong to the program. For example, an array has a specified size. Trying to access a cell index outside the specified size is a bad memory access. Looking at the line of code where the program crashed, we can see an access to the array z[y] at cell index y. We can ask the debugger for the value of y and compare it against the allowed range (z[] was defined as a three-element array, so the allowed range is 0 . . . 2):

```
(gdb) display y
1: y = 54389
(gdb)
```

As we suspected, the value for y is outside the allowed range for indices for the array z[]. Once again, we have quickly identified the point where the program has misbehaved and can now go about the process of determining if the program logic or implementation is at fault.

Using a debugger to discover where a program is crashing is probably the most popular use for a debugger. During program development, if a crash is observed, the first action should almost always be to run the program in a debugger to locate the problem.

## 1.3.2 Program Stuck in Infinite Loop

When a program runs for a long time without displaying anything new, or prompting the user for new input, then it is probably stuck in an infinite loop. This means that the code executing in the loop is never going to cause the conditional controlling the loop to fail, so that the loop runs over and over. Of course, a “long time” is a relative expression. Some programs may need 10 seconds, or a minute or longer, in order to complete a complex calculation. However, if you can go for a cup of coffee, check the baseball scores, come back and still see the program not responding, then it is probably stuck in an infinite loop. For example, suppose the following code is stored in the file infloop.c:

```
#include <stdio.h>

main()
{
    int x,y;

    for (x=0; x<10; x++)
    {
        y=y+x;
        if (y > 10)
x--;
    }
}
```

When we compile and execute this code, the program seems to “run forever”:

```
ahoover@video> gcc -o infinloop infinloop.c
ahoover@video> infinloop
_
```

The “_” symbol indicates the cursor. The program is running but never ends, so we never see the shell prompt again. Eventually we press CTRL-C to force the program to stop executing.

We can perform the same operation using the debugger, but pressing CTRL-C in the debugger does not cause the program to quit. Instead, it tells the debugger to pause program execution at whatever line is currently being executed. We can then look at the surrounding code to determine which loop is executing infinitely:

```
ahoover@video> gcc -g -o infinloop infinloop.c
ahoover@video> gdb infinloop
(gdb) run
Starting program: /home/ahoover/infinloop
- - [...user presses CTRL-C...]
Program received signal SIGINT, Interrupt.
0x08048444 in main () at infinloop.c:8
8           for (x=0; x<10; x++)
(gdb) display x
1: x = 0
(gdb) next
10          y=y+x;
1: x = 0
(gdb) next
11          if (y > 10)
1: x = 0
(gdb) next
12          x--;
1: x = 0
(gdb) next
8   for (x=0; x<10; x++)
1: x = -1
(gdb) next
10  y=y+x;
1: x = 0
(gdb)
```

After having watched a complete iteration of the loop, we find that the counter variable x has the same value (zero) at the beginning of every iteration. Since it never reaches 10, the loop never ends. Now we can go about the process of examining the code involving x within the loop to determine the problem.

This technique for debugging is particularly useful when there are many separate loops within a program. It is the fastest way to determine which loop is faulty, and a good way to determine why the loop is not terminating properly.

## 1.3.3 Program Working Partially

Sometimes a program is working correctly, up to a point, when it suddenly starts misbehaving. For example, a program may be processing a series of input commands from the user. For the first few commands, the program seems to work fine, but at some point it starts producing erroneous output. How can a debugger help find the problem? It can help by focusing time and effort on the code in question, skipping over all the code that is seemingly working correctly. For example, consider the following code:

```
#include <stdio.h>

main()
{
int choice;
float ppg,rpg;

ppg=rpg=0.0;
choice=0;
do
{
printf(" (1) Enter points per game\n");
printf(" (2) Enter rebounds per game\n");
printf(" (3) Quit\n");
scanf("%d",&choice);
if (choice == 1 || choice == 2)
{
printf("Amount: ");
if (choice == 1)
    scanf("%f", &ppg);
else if (choice == 2)
    scanf("%f", &rpg);
printf("Points=%f Rebounds=%f\n", ppg, rpg);
}
while (choice != 3);
}
```

The program is supposed to keep track of two statistics, the points per game and the rebounds per game. The program is supposed to allow the user to update these statistics, running until the user decides to quit. When this code is compiled and executed, however, the following happens:

```
ahoover@video> gcc -o wrong wrong.c
ahoover@video> wrong
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
1
Amount: 14
Points=14.000000 Rebounds=0.000000
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
2
Amount: 5.3
Points=5.300000 Rebounds=0.000000
(1) Enter points per game
(2) Enter rebounds per game
(3) Quit
```

The first option seemed to work fine, placing the entered value 14 into the ppg variable. But the second option put the entered value 5.3 into the wrong variable. What went wrong?

Using the debugger, we can work to find the problem. We recompile the program for debugging and load it into the debugger:

```
ahoover@video> gcc -g -o wrong wrong.c
ahoover@video> gdb wrong
(gdb)
```
