
they are closer to the level of human-readability than computer-readability. Figure 1-4 illustrates the concept of language levels.

### Figure 1-4

![](img/c9f24889fd2f47832bbfd58a740f2229_64_0.png)

Many high-level languages have been created. Table 1-1 lists a few of the well-known ones.

### Table 1-1 Well-Known High-Level Programming Languages

| Language | Description |
|---|---|
| BASIC | Beginner All-purpose Symbolic Instruction Code. A general programming language originally designed to be simple enough for beginners to learn. |
| C | A structured, general-purpose language developed at Bell Laboratories. C offers both high-level and low-level features. |
| C++ | Based on the C language. C++ offers object-oriented features not found in C. Also referred to as "C with Classes". |
| COBOL | Pronounced "CO-bol". A language invented by Microsoft for developing applications based on the Microsoft .NET platform. |
| FORTRAN | Formula Translation. A language designed for programming complex mathematical algorithms. |
| Java | An object-oriented language invented at Sun Microsystems. Java may be used to develop programs that can run on the Internet in a Web browser. |
| JavaScript | A scripting language used to add interactivity to Web pages. Despite its name, JavaScript is not related to Java. |
| Pascal | A structured, general-purpose language designed primarily for teaching programming. |
| Python | A general purpose language created in the early 1990s. It has become popular for both business and academic applications. |
| Ruby | A general purpose language created in the 1990s. It is becoming increasingly popular for programs that run on Web servers. |
| Visual Basic | A Microsoft programming language and software development environment that allows programmers to quickly create Windows-based applications. |

C++ is a widely used language because, in addition to the high-level features necessary for writing applications such as payroll systems and accounting programs, C++ also has low-level features. C++ is based on the C language, which was invented for purposes such as writing operating systems and compilers. Because C++ evolved from C, it carries all of C's low-level capabilities with it.

C++ is also popular because of its portability. This means that a C++ program can be written on one type of computer and then run on many other types of systems. This usually requires that the program is recompiled on each type of system, but the program itself may need little or no

NOTE: Programs written for specific graphical environments often require significant changes when moved to a different type of system. Examples of such graphical environments are Windows, the X-Window System, and the Mac OS X operating system.

## Source Code, Object Code, and Executable Code

When a C++ program is written, it must be typed into the computer and saved to a file. A text editor, which is similar to a word processing program, is used for this task. The statements written by the programmer are called source code. The file that they are saved in is called the source file.

After the source code is saved to a file, the process of translating it to machine language can begin. During the first phase of this process, a program called the preprocessor reads the source code. The preprocessor searches for special lines that begin with the # symbol. These lines contain commands, or directives, that tell the preprocessor to perform certain operations on the source code in some way. During the next phase the compiler steps through the preprocessed source code, translating each source code instruction into the appropriate machine language instruction. This process will uncover syntax errors that exist in the program. Syntax errors are illegal uses of key words, operators, punctuation, and other language elements. If the program is free of syntax errors, the compiler stores the translated machine language instructions, which are called object code, in an object file.

Although an object file contains machine language instructions, it is not a complete program. Here is why. C++ is conveniently equipped with a library of prewritten code for performing common operations, sometimes called routines. For example, the library contains hardware-specific code for displaying messages on the screen and reading input from the keyboard. It also provides routines for mathematical functions, such as calculating the square root of a number. This collection of code is called the run-time library. However, the linker almost always uses some part of it. When the compiler generates an object file, however, it does not include machine code for any run-time library routines the programmer might have used. During the last phase of the translation process, the linker combines the object file with the necessary library routines. Once the linker has finished with this step, an executable file is created. The executable file contains machine language instructions, or executable code, and is ready to run on the computer.

Figure 1-5 illustrates the process of translating a C++ source file into an executable file. The entire process of invoking the preprocessor, compiler, assembler, and linker is called a build action. For example, on a Linux system, the following command causes the C++ program named hello.cpp to be preprocessed, compiled, and linked. The executable code is stored in a file named hello.

```
g++ -o hello hello.cpp
```

### Figure 1-5

- Source code hello.cpp
- Preprocessor
- Modified source code
- Compiler
- Object code hello.obj
- Linker
- Executable code hello.exe

Source code is entered with a text editor by the programmer.

```cpp
// hello.cpp
#include <iostream>
using namespace std;
int main() {
    cout << "Hello World!";
    return 0;
}
```

Appendix M on the Student CD explains how compiling works in Microsoft Visual C++.

Many development systems, particularly those on personal computers, have integrated development environments (IDEs). These environments consist of a text editor, compiler, debugger, and other utilities integrated into a package with a single set of menus.

Preprocessing, compiling, linking, and even executing a program is done with a single click of a button, or by selecting a single item from a menu. Figure 1-6 shows a screen from the Microsoft Visual C++ IDE.

### Figure 1-6

![](img/c9f24889fd2f47832bbfd58a740f2229_69_0.png)

## Checkpoint

- 1.10 What is an algorithm?
- 1.11 Why were computer programming languages invented?
- 1.12 What is the difference between a high-level language and a low-level language?
- 1.13 What does portability mean?
- 1.14 Explain the operations carried out by the preprocessor, compiler, and linker.
- 1.15 Explain what is stored in a source file, an object file, and an executable file.
- 1.16 What is an integrated development environment?

## 1.4 What Is a Program Made of?

### CONCEPT: There are certain elements that are common to all programming languages.

### Language Elements

All programming languages have a few things in common. Table 1-2 lists the common elements found in almost every language.

### Table 1-2 Programming Language Elements

| Language Element | Description |
| :--- | :--- |
| Key Words | Words that have a special meaning. Key words may only be used for their intended purpose. Key words are also known as reserved words. |
| Programmer-Defined Identifiers | Words or names defined by the programmer. They are symbolic names that usually represent a memory location or a set of operations. |
| Operators | Operators perform operations on one or more operands. An operand is usually a piece of data, like a number. |
| Punctuation | Punctuation characters, such as the beginning or ending of a statement, mark where one statement ends and another begins. |
| Syntax | Rules that must be followed when constructing a program. Syntax dictates how key words and operators may be used, and where punctuation symbols must appear. |

Let's look at some specific parts of Program 1-1 (the pay-calculating program) to see examples of each element listed in the table above. For convenience, Program 1-1 is listed again.
