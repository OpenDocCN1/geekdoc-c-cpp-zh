cursor in the editor to a word we want to look up and press F1. Users can obtain almost all technical information on Visual C++ 6.0 through the help system, which is one of the reasons Visual C++ is called a friendly development environment.

![](bbox=[0.178, 0.19, 0.893, 0.55])

Figure 7.54: Display formats of Debug windows.

# 7.6 Examples of debugging

# 7.6.1 Demonstration of basic debugging steps

We shall use a simple program to learn the necessary steps of debugging. The program is given in Figure 7.55.

# 7.6.1.1 Tracing by setting breakpoints

As shown in Figure 7.55, we insert a breakpoint at the printf statement. To run the program to breakpoint, we select command Build->Start Debug->Go or press hotkey F5. The program will be executed until the first breakpoint is encountered. A yellow arrow was inserted to the left of the current line by the debugger, indicating the next statement to be executed. Users can inspect data like