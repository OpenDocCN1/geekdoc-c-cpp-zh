# TABLE 1.3 High-Level Languages

| Language | Origin / Application Area |
|---|---|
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

Although an object file contains machine instructions, not all of the instructions are complete. High-level languages provide the software developer with many named chunks of code for operations that the developer will likely need. Almost all high-level language programs use at least one of these chunks of code called *functions* that reside in other object files available to the system. The **linker** program combines these prefabricated functions with the object file, creating a complete machine language program that is ready to run. For your sample program, the linker might name the executable file it creates *myprog.exe*.

linker software that combines object files and resolves cross-references to create an executable machine language program

As long as *myprog.exe* is just stored on your disk, it does nothing. To run it, the loader must copy all its instructions into memory and direct the CPU to begin execution with the first instruction. As the program executes, it takes input data from one or more sources and sends results to output and/or secondary storage devices.

integrated development environment (IDE) software package combining a word processor, compiler, linker, loader, and tools for finding errors

Some computer systems require the user to ask the OS to carry out separately each step illustrated in Fig. 1.11. However, most high-level language compilers are sold as part of an **integrated development environment (IDE)**, a package that combines a simple word processor with a compiler, linker, and loader. Such environments give the developer menus from which to select the next step, and if the developer tries a step