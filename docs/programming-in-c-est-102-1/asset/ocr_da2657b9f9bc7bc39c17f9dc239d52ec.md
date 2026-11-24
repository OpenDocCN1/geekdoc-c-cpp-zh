| Feature | Compiler | Interpreter |
|---|---|---|
| Scanning | Compiler scans the entire program first before translating into machine code. | Interpreter scans and translates the program line by line to equivalent machine code. |
| Working | Compiler takes entire program as input. | Interpreter takes single instruction as input. |
| Code Generation | Intermediate object code is generated in case of compiler. | In case of interpreter, no intermediate object code is generated. |
| Execution Time | Compiler takes less execution time when compared to interpreter. | Interpreter takes more execution time when compared to compiler. |
| Memory Requirement | Compiler requires more memory than interpreter. | Interpreter needs less memory when compared to compiler. |
| Modification | If you happen to make any modification in program you have to recompile entire program i.e., scan the whole program every time after modification. | If you make any modification and if that line has not been scanned, then no need to recompile entire program. |
| Speed | Compiler is faster when compared to interpreter. | Interpreter is slower when compared to compiler. |
| At Execution | There is usually no need to compile program every time (if not modified) at execution time. | Every time program is scanned and translated at execution time. |
| Error Detection | Compiler gives you the list of all errors after compilation of whole program. | Interpreter stops the translation at the error generation and will continue when error get solved. |
| Debugging | Compiler is slow for debugging because errors are displayed after entire program has been checked. | Interpreter is good for fast debugging. |
| Examples | C, COBOL, C#, C++, etc | Python, VB, Java Script etc. |

# 1.3 Introduction to structured approach to programming

Structured Programming Approach, as the word suggests, can be defined as a programming approach in which the program is made as a single structure. It means that the code will execute the instruction by instruction one after the other. It doesn't support the possibility of jumping from one instruction to some other with the help of any statement like