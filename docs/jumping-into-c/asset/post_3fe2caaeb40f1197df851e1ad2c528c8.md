
## Chapter 20: Debugging with Code::Blocks

You've now learned many powerful programming techniques, but it can be difficult to track down bugs in more complicated programs. Fortunately, there is a tool that can help you with this, called a **debugger**. A debugger is a tool that allows you to check the state of your program while it's running to make it easier to understand what it's really doing. New programmers often put off learning to use a debugger because it seems onerous or unnecessary. It is true that you have to learn the tool in order to use it. But not learning to use a debugger is penny-wise, pound-foolish. Debuggers save scads of time—using a debugger is like learning to walk instead of crawl. You'll need some practice, and you'll stumble along at first—but when you get it working, you'll really be cranking.

This chapter will cover the Code::Blocks debugger, since you should have it already installed if you're running Windows and went through the Code::Blocks setup from earlier. However, the concepts are generic, and there are many different debuggers. I've provided plenty of screenshots so that you can follow along even if you aren't using Windows, so you can see what a debugger looks like. Your development environment will almost certainly have its own debugger.⁴⁷

Throughout this chapter, I'll use buggy programs to demonstrate real-life debugging. For each example, you can create a New Code::Blocks project with this program (or create a project in your development environment of choice) if you want to follow along.

The first program below is supposed to compute interest rates, compounded annually, on a particular amount of money. Unfortunately, it has a bug and prints out the wrong value.

```cpp
#include <iostream>
using namespace std;

double computeInterest (double base_val, double rate, int years)
{
    double final_multiplier;
    for ( int i = 0; i < years; i++ )
    {
        final_multiplier *= (1 + rate);
    }
    return base_val * final_multiplier;
}

int main ()
{
    double base_val;
    double rate;
    int years;
    cout << "Enter a base value: ";
    cin >> base_val;
    cout << "Enter an interest rate: ";
    cin >> rate;
    cout << "Enter the number of years to compound: ";
    cin >> years;
    cout << "After " << years << " you will have " << computeInterest(
    base_val, rate, years) << " money" << endl;
}
```

Sample Code 44: bug1.cpp

Here's the result of running this program:

```
Enter a base value: 100
Enter an interest rate: .1
Enter the number of years to compound: 1
After 1 you will have 1.40619e+306 money
```

Not so good! 1.40618e+306 is definitely the wrong amount of money! Clearly we have a bug. Let's try running this in a debugger to see where our problem comes from.

### Starting out

We need to make sure that Code::Blocks is properly configured to make debugging easy. To do this, we need to produce what are called **debugging symbols**. Debugging symbols let the debugger figure out which line of code is currently being executed so that you can know where you are in the program. To make sure you have your symbols set up correctly, in Code::Blocks go to Project | Build options. You should see a dialog like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_222_0.png)

You want to make sure that you have the "Produce debugging symbols" option checked for the "Debug" target. You will also want to make sure that you have selected "Debug" as the target for the project, under Build|Select Target|Debug.

![](img/e68e8272f74b9dde8e9c983cc672bfec_223_0.png)

This will make sure that you build your program using the debugging symbols that you set up for the "Debug" target.

If you don't have both a "Debug" and a "Release" target, then you can just set the "Produce debugging symbols [-g]" checkbox for your current build target. 48 Also make sure that "Strip all symbols from binary (minimizes size) [-s]" is NOT checked. (You normally create these build target types when creating your project. The easiest way to make sure that you've got the right settings is to just go with the Code::Blocks defaults during project setup.)

Once everything is set up, you're ready to go. If you built your program earlier but had to change your configuration, you will need to rebuild it now. Once that's done, you are able to debug!

### Breaking in

The value of the debugger is that it lets us see what the program is doing—what code is executing and the values of our variables. To look at this information, we need to have it break into the program, but not in the burglary sense; we need to make our debugger pause the program execution. We do this by setting a breakpoint somewhere in the program and then running the program under the debugger. The debugger will execute the program until it hits the line of code with the breakpoint. At that point, the debugger will let you look around your program or advance the program line-by-line and check how the each line of code affects your variables.

Let's set a breakpoint early in the program, at the start of the main function, so we can watch the execution of the entire program. To do that, put your cursor on the line

```
double base_val;
```

and go to "Debug|Toggle Breakpoint" (or press F5). This will set a little red dot on the sidebar next to this line of code--this dot tells you that this line is a breakpoint:

![](img/e68e8272f74b9dde8e9c983cc672bfec_224_0.png)

You can set or unset the breakpoint using the toggle breakpoint command, or you can click on the dot. Now that we have a breakpoint, we can execute our program! Go to Debug|Start (or press F8).

![](img/e68e8272f74b9dde8e9c983cc672bfec_224_1.png)

Once you do this, your program will execute as it normally would, until the breakpoint is hit. In this case, it will hit the breakpoint pretty much immediately since it's the first line of the program.

Now you should see the debugger open, and it should look something like this:

```
int main()
{
    double base_val;
    double rate;
    int years;

    cout << "Enter a base value: ";
    cin >> base_val;
    cout << "Enter an interest rate: ";
    cin >> rate;
    cout << "Enter the number of years to compound: ";
    cin >> years;

    cout << "After " << years << " you will have " << computeInterest( base_val, rate, years ) << " money" << endl;
}
```

(There may also be some other windows open—we’ll talk about those in a minute.) The first thing to notice is the yellow triangle below the red dot. This triangle shows you the line of code that will execute next. It’s a couple of lines below your dot. It’s not right on the dot because there isn’t really any machine code—the code the processor executes that resulted from compiling your C++ code—associated with the variable declarations, so our breakpoint, despite looking like it is on line 17, is actually on line 20! (The numbers to the left of the dot and triangle are line numbers.)

You should also have a "Watches" window open—it looks something like this (the numbers you see may be different):

![](img/e68e8272f74b9dde8e9c983cc672bfec_225_0.png)

If you don't see it, poke around—it may be located behind some other windows in your debugger.

I’ve expanded out the two items in the watch window—the "Local variables" and the "Function Arguments". The watch window shows you all the currently available variables—either local variables or function arguments—and what their values are. Notice that the values here look like gibberish! The reason is that we haven’t initialized them yet—that’s what the next couple of lines in the program are for.49

⁴⁷ If you run Linux, you can use GDB. If you are using Visual Studio or Visual Studio Express, it comes with its own very good debugger. There are also other standalone debuggers you can use that are beyond the scope of this book, including WinDBG, which comes as part of Microsoft's Debugging Tools for Windows: http://www.microsoft.com/whdc/devtools/debugging/default.mspx. Apple XCode also provides a debugger.

48 If you are using g++ then you need to provide the -g command line argument to the compiler in order to produce symbols. If you're using Xcode, it will automatically take care of including symbols.
