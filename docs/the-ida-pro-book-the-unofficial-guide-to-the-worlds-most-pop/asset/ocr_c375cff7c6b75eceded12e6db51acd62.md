IDA has replaced all constant offsets with symbolic names corresponding to the symbols in the stack view and their relative offsets from the stack frame pointer. This is in keeping with IDA’s goal of generating a higher-level disassembly. It is simply easier to deal with symbolic names than numeric constants. In fact, as we will see later, IDA allows us to change the names of any stack variable to whatever we wish, making the names that much easier for us to remember. The summary stack view serves as a map from IDA-generated names to their corresponding stack frame offsets. For example, where the memory reference [ebp+arg_8] appears in the disassembly, [ebp+40h] or [ebp+16] could be used instead. If you prefer numeric offsets, IDA will happily show them to you. Right-clicking arg_8 at ① yields the context-sensitive menu shown in Figure 6-5, which contains several options to change the display format.

![](bbox=[0.23, 0.3, 0.66, 0.51])

Figure 6-5: Selecting an alternate display format

In this example, since we have source code available for comparison, we can map the IDA-generated variable names back to the names used in the original source using a variety of clues available in the disassembly.

+   1. First, demo_stackframe takes three parameters: a, b, and c. These correspond to variables arg_0, arg_4, and arg_8 respectively (though arg_0 is missing in the disassembly because it is never referenced).
+   2. Local variable x is initialized from parameter c. Thus var_c corresponds to x since it is initialized from arg_8 at ①.
+   3. Similarly, local variable y is initialized from parameter b. Thus var_5c corresponds to y since it is initialized from arg_4 at ①.
+   4. Local variable z corresponds to var_60 since it is initialized with the value 10 at ①.
+   5. The 64-byte character array buffer begins at var_58 since buffer[0] is initialized with A (ASCII 0x41) at ①.