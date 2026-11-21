to make use of the FPU. I tested the code on a 300MHz Pentium-II-based computer running the Microsoft Windows 2000 operating system. In fact, I configured the compiler to generate a DOS executable, which was run in a DOS window.

Finally, you can also adapt the port provided in this chapter to other 80x86 compilers as long as they generate real-mode code. You will most likely have to change some of the compiler options and assembler directives if you use a different development environment.

Table 15.1 shows the Borland C/C++ compiler v4.51 options (i.e., flags) supplied on the command line. These settings are used to compile the port, as well as example code provided in Chapter 1.

# Figure 15.1 80x86 real-mode register model.

![](bbox=[0.09, 0.265, 0.895, 0.715])