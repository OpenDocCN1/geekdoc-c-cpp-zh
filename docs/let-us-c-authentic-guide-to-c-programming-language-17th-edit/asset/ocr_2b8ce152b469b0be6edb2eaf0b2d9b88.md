![](bbox=[0.18, 0.12, 0.82, 0.47])

# Figure 12.1

Figure 12.2 summarizes the role played by each program during the build process.

| Program | Input | Output |
| :--- | :--- | :--- |
| Editor | Program typed from keyboard | C source code containing program and preprocessor commands |
| Preprocessor | C source code file | Expanded Source code file created after processing preprocessor commands |
| Compiler | Expanded Source code file | Assembly language code |
| Assembler | Assembly language code | Relocatable Object code in machine language |
| Linker | Object code of our program and object code of library functions | Executable code in machine language |

# Figure 12.2