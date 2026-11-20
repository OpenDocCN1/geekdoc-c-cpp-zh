has access to more registers. It can use these registers instead of the stack to pass arguments during a function call, resulting in better performance. But moving from a 32- to a 64-bit executable can cause your programs' memory footprint to increase (because many 4-byte variables are now 8-byte variables), sometimes dramatically. The larger size can mean more instruction cache misses, which results in worse performance.

# Compiling for 64-Bit

To compile a program as 64-bit, you must tell the compiler that you want 64-bit. If you are compiling with gcc from the command line, you need to use the `-arch` flag. The following command compiles `program.m` into a 64-bit executable:

```
gcc -arch x86_64 program.m -framework Foundation
```

If you specify more than one `-arch` flag, gcc builds a universal binary that contains an executable for each of the architectures you specify. For example, the following line compiles `program.m` into a three-way universal binary (also known as a fat binary) with executables for 32-bit PowerPC, 32-bit Intel, and 64-bit Intel:

```
gcc -arch ppc -arch i386 -arch x86_64 -arch ppc program.m -framework Foundation
```

Universal binaries let you build a program as 64-bit for users with recent Intel machines, but retain compatibility for users with older Intel or PowerPC machines. The disadvantages of a universal binary are that the compile times are longer (the compiler has to build the program several times over), and the file size of the executable is several times larger (a universal binary is made up of a binary for each architecture, glued together as a single file). However, the in-memory footprint of a program executed from a universal binary is not larger: The loader only loads the executable that is appropriate for the current environment.

To compile a project as 64-bit or as a universal binary using Xcode, you set the architecture in the Build tab of the Project settings window, as shown in Figure C.1 on the next page.

# More Information

The Apple documents on 64-bit Mac OS X are located at: http://developer.apple.com/mac/library/documentation/Darwin/Conceptual/64bitPorting/intro/intro.html

The Cocoa-specific 64-bit documents are located at: http://developer.apple.com/mac/library/documentation/Cocoa/Conceptual/Cocoa64BitGuide/Introduction/Introduction.html