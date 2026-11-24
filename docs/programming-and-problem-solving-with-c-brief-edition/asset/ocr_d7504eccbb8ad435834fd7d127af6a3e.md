languages or machine code because they are closer to English and other natural languages (see FIGURE 1.4). A program called a compiler translates programs written in certain high-level languages (C++, Java, Visual Basic, and Ada, for example) into machine language. If you write a program in a high-level language, you can run it on any computer that has the appropriate compiler. This is possible because most high-level languages are standardized, which means that an official description of the language exists.

A program in a high-level language is called a source program. To the compiler, a source program is just input data. It translates the source program into a machine language program called an object program (see FIGURE 1.5). If there are errors in the program, the compiler instead generates one or more error messages indicating the nature and location of the errors.

One benefit of using standardized high-level languages is that they allow you to write portable (or machine-independent) code. As Figure 1.5 emphasizes, a single C++ program can be used on different machines, whereas a program written in assembly language or machine language is not portable from one computer to another. Because each computer has its own machine language, a machine language program written for computer A will not run on computer B.

It is important to understand that compilation and execution are two distinct processes. During compilation, the computer runs the compiler program. During execution, the object program is loaded into the computer's memory unit, replacing the compiler program. The computer then runs the object program, doing whatever the program instructs it to do (see FIGURE 1.6).

> Compiler A program that translates a high-level language into machine code.
> Source program A program written in a high-level programming language.
> Object program The machine language version of a source program.

![](bbox=[0.1, 0.53, 0.78, 0.93])