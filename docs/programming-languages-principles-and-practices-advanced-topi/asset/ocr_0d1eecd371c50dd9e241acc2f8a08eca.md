# 1.5 Language Translation

For a programming language to be useful, it must have a translator—that is, a program that accepts other programs written in the language in question and that either executes them directly or transforms them into a form suitable for execution. A translator that executes a program directly is called an interpreter, while a translator that produces an equivalent program in a form suitable for execution is called a compiler.

As shown in Figure 1-8, interpretation is a one-step process, in which both the program and the input are provided to the interpreter, and the output is obtained.

![](bbox=[0.3, 0.29, 0.7, 0.44])

An interpreter can be viewed as a simulator for a machine whose “machine language” is the language being translated.

Compilation, on the other hand, is at least a two-step process: the original program (or source program) is input to the compiler, and a new program (or target program) is output from the compiler. This target program may then be executed, if it is in a form suitable for direct execution (i.e., in machine language). More commonly, the target language is assembly language, and the target program must be translated by an assembler into an object program, and then linked with other object programs, and loaded into appropriate memory locations before it can be executed. Sometimes the target language is even another programming language, in which case a compiler for that language must be used to obtain an executable object program.

Alternatively, the target language is a form of low-level code known as byte code. After a compiler translates a program’s source code to byte code, the byte code version of the program is executed by an interpreter. This interpreter, called a virtual machine, is written differently for different hardware architectures, whereas the byte code, like the source language, is machine-independent. Languages such as Java and Python compile to byte code and execute on virtual machines, whereas languages such as C and C++ compile to native machine code and execute directly on hardware.

The compilation process can be visualized as shown in Figure 1.9.