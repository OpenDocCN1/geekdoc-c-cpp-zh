
### FIGURE 1.9 Entering a UNIX Command for Directory Display

```
mycomputer:-> ls temp/misc
Gridvar.c Gridvar.exe Gridok.txt

mycomputer:-> 
```

Gridvar.exe , Gridok.txt ) in subdirectory misc of directory temp. In this case, the prompt is mycomputer:-> (In this figure, and in all subsequent figures showing program runs, input typed by the user is shown in color to distinguish it from computer-generated text).

Most modern operating systems have a graphical user interface that provides the user with a system of icons and menus. To issue commands, the user moves the mouse or touchpad cursor to point to the appropriate icon or menu selection and clicks a button once or twice. Figure 1.10 shows the window that

### FIGURE 1.10 Accessing Secondary Storage Devices Through Windows

![](img/e2e5ec857f54673e4aa2136a3f11f564_46_0.png)

pops up in Microsoft Windows 7 when you left-click on the Start icon and then left-click on Computer. You can view the directories of the hard drive (C:), backup drive (F:), optical drive (D:), or flash drive (E:) by double-clicking the appropriate icon.

## Application Software

- **application** software used for a specific task, such as word processing, accounting, database management, playing a game, or checking the weather forecast
- **install** make an application available on a computer by copying it to the computer's hard drive

**Application** programs are developed to assist a computer user in accomplishing specific tasks. For example, a word-processing application such as Microsoft Word or OpenOffice.org Writer helps to create a document, a spreadsheet application such as Microsoft Office Excel helps to automate tedious numerical calculations and to generate charts that depict data, and a database management application such as Microsoft Office Access or Oracle assists in data storage and quick keyword-based access to large collections of records.

Computer users typically purchase application software by downloading files from the Internet and **install** the software by following on-screen directions that copy the programs to the hard disk. When buying software, you must always check that the program you are purchasing is compatible with both the operating system and the computer hardware you plan to use. We have already discussed some of the differences among operating systems; now we will investigate the different languages understood by different processors.

## Computer Languages

- **machine language** binary number codes understood by a specific CPU
- **assembly language** mnemonic codes that correspond to machine language instructions
- **high-level language** machine-independent programming language that combines algebraic expressions and English symbols

Developing new software requires writing lists of instructions for a computer to execute. However, software developers rarely write in the language directly understood by a processor, since this machine language is a collection of binary numbers. Another drawback of machine language is that it is not standardized: There is a different machine language for every type of CPU. This same drawback also applies to the somewhat more readable assembly language, a language in which computer operations are represented by mnemonic codes rather than binary numbers and variables can be given names rather than binary memory addresses. Table 1.2 shows a tiny machine language program fragment that adds two numbers and the equivalent fragment in assembly language. Notice that each assembly language instruction corresponds to exactly one machine instruction: The assembly language memory cells labeled A and B are space for variables; they are not instructions. The symbol ? indicates that we do not know the contents of the memory cells with addresses 00000101 and 00000110.

To write programs that are independent of the processor on which they will be executed, software designers use high-level languages that combine algebraic expressions and symbols taken from English. For example, the machine/assembly

### TABLE 1.2 A Machine Language Program Fragment and Its Assembly Language Equivalent

| Memory Addresses | Machine Language Instructions | Assembly Language Instructions |
|---|---|---|
| 00000000 | 00000000 | CLA |
| 00000001 | 00010101 | ADD A |
| 00000010 | 00010110 | ADD B |
| 00000011 | 00110101 | STA A |
| 00000100 | 01110111 | HLT |
| 00000101 | ? | A ? |
| 00000110 | ? | B ? |

language program fragment shown in Table 1.2 would be a single statement in a high-level language:

```
a = a + b;
```

This statement means “add the values of variables a and b, and store the result in variable a (replacing a’s previous value).”

- **compiler** software that translates a high-level language program into machine language
- **source file** file containing a program written in a high-level language; the input for a compiler
- **syntax** grammar rules of a programming language
- **object file** file of machine language instructions that is the output of a compiler

There are many high-level languages available. Table 1.3 lists some of the most widely used ones along with some information about their origins and the application areas that first popularized them. Although programmers find it far easier to express problem solutions in high-level languages, there remains the problem that computers do NOT understand these languages. Thus, before a high-level language program can be executed, it must first be translated into the target processor’s machine language. The program that does this translation is called a compiler. Figure 1.11 illustrates the role of the compiler in the process of developing and testing a high-level language program. Both the input to and the output from the compiler (when it is successful) are programs. The input to the compiler is a source file (containing the text of a high-level language program. The software developer creates this file by using a word processor or editor. The format of the source file is text, which means that it is a collection of character codes. For example, you might type a program into a file called myprog.c. The compiler will scan this source file, checking the program to see if it follows the high-level language’s syntax (grammar) rules. If the program is syntactically correct, the compiler saves in an object file the machine language instructions that carry out the program’s purpose. For program myprog.c, the object file created might be named myprog.obj. Notice that this file’s format is binary. This means that you should not send it to a printer, display it on your screen, or try to work with it in a word processor

| Language | Origin / Application Area |
| :--- | :--- |
| C | Systems programming language originally used in the development of the UNIX operating system; now used in a wide range of applications |
| C++ | Adds object-oriented features to C; used in a wide range of applications including game development |
| Objective C | Adds to C object capabilities and messaging; used by Apple for systems programming and iPhone application software |
| Perl | Used in creation of interactive web pages, graphics, and network programming |
| Python | General-purpose high-level language that emphasizes readability of code |
| Java | General-purpose language used in wide range of applications including Web programming and Android application software |
| JavaScript | Used in web browsers both for client-side interaction with user and in web server programs |
| PHP | Designed for web development; code is interpreted by a program running on a web server to generate a dynamic web page |
| C# | Adds object-oriented and component-oriented features to C; developed by Microsoft for its .NET initiative |

because it will appear to be meaningless garbage to a word processor, printer, or screen. If the source program contains syntax errors, the compiler lists these errors but does not create an object file. The developer must return to the word processor, correct the errors, and recompile the program.

**linker** software that combines object files and resolves cross-references to create an executable machine language program

Although an object file contains machine instructions, not all of the instructions are complete. High-level languages provide the software developer with many named chunks of code for operations that the developer will likely need. Almost all high-level language programs use at least one of these chunks of code called _functions_ that reside in other object files available to the system. The **linker** program combines these prefabricated functions with the object file, creating a complete machine language program that is ready to run. For your sample program, the linker might name the executable file it creates `myprog.exe`.

As long as `myprog.exe` is just stored on your disk, it does nothing. To run it, the loader must copy all its instructions into memory and direct the CPU to begin execution with the first instruction. As the program executes, it takes input data from one or more sources and sends results to output and/or secondary storage devices.

**integrated development environment (IDE)** software package combining a word processor, compiler, linker, loader, and tools for finding errors

Some computer systems require the user to ask the OS to carry out separately each step illustrated in Fig. 1.11. However, most high-level language compilers are sold as part of an **integrated development environment (IDE)**, a package that combines a simple word processor with a compiler, linker, and loader. Such environments give the developer menus from which to select the next step, and if the developer tries a step
