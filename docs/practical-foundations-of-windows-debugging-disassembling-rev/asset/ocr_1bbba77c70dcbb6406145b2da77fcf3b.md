# # Chapter x64.12: More Instructions

# ## CPU Flags Register

In addition to registers, CPU also contains a special 64-bit RFLAGS register where certain bits are set or cleared in response to arithmetic and other operations. Some bit values can be manipulated by separate machine instructions, and their values affect code execution.

For example, DF bit (Direction Flag) determines the direction of memory copy operations and can be set by STD and cleared by CLD instructions. It has the default value of 0, and its location is shown in Picture x64.12.1 where only the first 32 bits of 64-bit RFLAGS are shown.

![](bbox=[0.17, 0.32, 0.885, 0.55])