targeted for Intel Itanium platform would generate the assembly code using the instructions understood by Intel Itanium. Likewise, the same C program, when compiled using a compiler targeted for Intel Pentium V, is likely to generate a different assembly language code. The assembly code is typically stored in .ASM file. Thus, for PR1.I the assembly code would be stored in PR1.ASM.

# Assembling

The job of the Assembler is to translate .ASM program into Relocatable Object code. Thus, if the assembly language instructions are present in PR1.ASM then the relocatable object code gets stored in PR1.OBJ.

Here the word ‘Relocatable’ means that the program is complete except for one thing—no specific memory addresses have yet been assigned to the code and data sections in the relocatable code. All the addresses are relative offsets.

The .OBJ file that gets created is a specially formatted binary file. The object file contains a header and several sections. The header describes the sections that follow. These sections are:

+   (a) Text section – This section contains machine language code equivalent to the expanded source code.

+   (b) Data Section – This section contains global variables and their initial values.

+   (c) Bss (Block Started by Symbol) section – This section contains uninitialized global variables.

+   (d) Symbol Table – This section contains information about symbols found during assembling of the program. Typical information present in the symbol table includes:

+   - Names, types and sizes of global variables.

+   - Names and addresses of functions defined in source code.

+   - Names of external functions like printf( ) and scanf( ).

Although there are machine language instructions in the .OBJ file it cannot be executed directly. This is because of following reasons:

+   (a) The external functions like printf( ) are not present in the .OBJ file.