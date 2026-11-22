If I want to see how the `budget` variable gets changed (which is the result of the logic error), I can do two things. First, I can execute the program instruction by instruction, simply by clicking the Step Into button on the Debugger area toolbar. I can keep clicking that Step Into button at every instruction until I get to where I want to be (which, by the way, can be a long and winding road).

In this case, I execute `budget += [dollars doubleValue];` and then go on to the next instruction, as you can see in Figure 8-11. `budget` has been changed to 1100, and the computer did exactly what I told it to do, which was to add rather than subtract the transaction amount.

The Debugger area gives you a number of other options for making your way through your program in addition to Step Into. For example, you could try one of the following:

+   - **Step Over** gives you the opportunity to skip over an instruction.
+   - **Step Out** takes you out of the current method.
+   - **Continue** tells the program to continue its execution.

![](bbox=[0.22, 0.5, 0.91, 0.89])

**Figure 8-11:** Stepping into the instruction and watching the variable change.