time it is needed. This is shown in Figure 1-18. As shown in the figure, compiling and executing are two different processes.

# Figure 1-18 Compiling a high-level program and executing it

![](bbox=[0.25, 0.17, 0.88, 0.3])

Some programming languages use an interpreter, which is a program that both translates and executes the instructions in a high-level language program. As the interpreter reads each individual instruction in the program, it converts it to a machine language instruction and then immediately executes it. This process repeats for every instruction in the program. This process is illustrated in Figure 1-19. Because interpreters combine translation and execution, they typically do not create separate machine language programs.

# Figure 1-19 Executing a high-level program with an interpreter

![](bbox=[0.25, 0.59, 0.88, 0.73])

The interpreter translates each high-level instruction to its equivalent machine language instructions and immediately executes them. This process is repeated for each high-level instruction.

The statements that a programmer writes in a high-level language are called source code, or simply code. Typically, the programmer types a program's code into a text editor and then saves the code in a file on the computer's disk. Next, the programmer uses a compiler to translate the code into a machine language program or an interpreter to translate and execute the code. If the code contains a syntax error, however, it cannot be translated. A syntax error is a mistake such as a misspelled keyword, a missing punctuation character, or the incorrect use of an operator. When this happens, the compiler or interpreter displays an error message, indicating that the program contains a syntax error. The programmer corrects the error and then attempts once again to translate the program.