![](bbox=[0.146, 0.106, 0.796, 0.686])

FIGURE 12-2

The function `WinMain()` communicates with Windows by calling some of the Windows API functions. The same applies to `WindowProc()`. The integrating factor in your Windows program is Windows itself, which links to both `WinMain()` and `WindowProc()`. You will take a look at what the pieces are that make up `WinMain()` and `WindowProc()` and then assemble the parts into a working example of a simple Windows program.

# The WinMain() Function

The `WinMain()` function is the equivalent of the `main()` function in a console program. It's where execution starts and where the basic initialization for the rest of the program is carried out.