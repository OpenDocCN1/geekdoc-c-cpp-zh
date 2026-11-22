Register Window

Disassembly Window

Source Editor

Symbols Window

![](bbox=[0.193, 0.146, 0.893, 0.563])

Command Window

Call Stack

Memory Window

Figure 3.50. A debug example for our sample project MyProject. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

The Call Stack window shows the function nesting and variables of the current program location. The addresses for all modules and names of variables used in this project are shown in the Symbols Window. Go to the Debug/Stop menu to stop this debug process.

Because we did not use any debug function, some debug-related windows and functions, such as Memory Window and Peripheral Window, did not show up in our debug process.

# 3.6.5 The ARM® Trace Feature

The Keil® µVision5 IDE and Debugger supports Cortex-M devices with dedicated windows which display debug information, trace records, state changes, and instruction trace.

The Run-Stop Debugging, as described in the last section, has some limitations that become apparent when testing time-critical programs, such as motor control or communication applications. As an example, breakpoints and single stepping commands change