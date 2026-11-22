![](bbox=[0.102, 0.098, 0.805, 0.318])

Generally, a user ARM® Cortex®-M4 application program can be developed and built with the following five steps:

+   1. Source Editor: Create user’s source code files, either C codes (.c) or assembly codes (.s).
+   2. Compiler or Assembler: Translate the user’s codes to the machine object codes (.o).
+   3. Linker: Connect the system library files with the user’s object files to create the final executable file (image files: .axf).
+   4. Loader and Debugger: Load or download the user’s executable or image files to the flash memory in the development board and perform debugging functions.
+   5. Runner: Run the user’s program in the flash memory.

The Keil® ARM® MDK μVersion5 provides all of these five components. The compiler and assembler are armcc and armasm. The linker is armlink. The user’s executable or image file (.afx) can be downloaded into the 256-KB flash memory space. Then two options can be selected by the users. A debugging function is available in the MDK μVersion5 IDE, which can be used to debug and test the users program. The users can also run the program in the flash memory space.

As we mentioned, over hundreds of assembly instructions are provided by ARM® Cortex®-M4 processor. However, you do not need to know them in detail because all of these instructions can be replaced by the related C codes. You can easily develop your program using the C language and convert it to the object file with the help of the ARM® Compiler armcc.

In the following sections, we will provide a brief introduction and illustration about the ARM® Cortex®-M4 instruction set. The main purpose of introducing these assembly instructions is to enable users to have a basic idea about them and use some of them during the debugging process if it is necessary.

# 4.3 INTRODUCTION TO ARM® CORTEX®-M4 ASSEMBLY INSTRUCTION SET

There are about 203 instructions in the ARM® Cortex®-M4 instruction set excluding the FPU related instructions. All of these instructions can be categorized into 14 groups based on the functions of those instructions. These groups include: