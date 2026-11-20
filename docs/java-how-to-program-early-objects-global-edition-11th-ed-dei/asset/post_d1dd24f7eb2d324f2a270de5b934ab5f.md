
(The StreamTokenizer class from the Java.io package can be used.) Recall that every statement begins with a line number followed by a command. As the compiler breaks a statement into tokens, if the token is a line number, a variable or a constant, it’s placed in the symbol table. A line number is placed in the symbol table only if it’s the first token in a statement. The symbolTable object is an array of TableEntry objects representing each symbol in the program. There is no restriction on the number of symbols that can appear in the program. Therefore, the symbolTable for a particular program could be large. Make it a 100-element array for now. You can increase or decrease its size once the program is working.

![](img/4280821619cd5e3c795c4b5e26f298e0_941_0.png)

Fig. 21.29 | Writing, compiling and executing a Simple language program.

Each TableEntry object contains three fields. Field symbol is an integer containing the Unicode representation of a variable (remember that variable names are single characters), a line number or a constant. Field type is one of the following characters indicating the symbol’s type: 'c' for constant, 'l' for line number or 'v' for variable. Field location contains the Simpletron memory location (00 to 99) to which the symbol refers. Simpletron memory is an array of 100 integers in which SML instructions and data are stored. For a line number, the location is the element in the Simpletron memory array at which the SML instructions for the Simple statement begin. For a variable or constant, the location is the element in the Simpletron memory array in which the variable or constant is stored. Variables and constants are allocated from the end of Simpletron’s memory backward. The first variable or constant is stored at location 99, the next at location 98, and so on.

The symbol table plays an integral part in converting Simple programs to SML. We learned in Chapter 7 that an SML instruction is a four-digit integer comprised of two parts—the operation code and the operand. The operation code is determined by commands in Simple. For example, the simple command input corresponds to SML operation code 10 (read), and the Simple command print corresponds to SML operation code 11 (write). The operand is a memory location containing the data on which the operation code performs its task (e.g., operation code 10 reads a value from the keyboard and stores it in a memory location specified by the operand). The compiler searches symbolTable to determine the Simpletron memory location for each symbol, so the corresponding operand can be used to complete the SML instruction.

The compilation of each Simple statement is based on its command. For example, after the line number in a rem statement is inserted in the symbol table, the remainder of the statement is ignored by the compiler, because a remark is for documentation purposes only. The input, print, goto and end statements correspond to the SML read, write, branch (to a specific location) and halt instructions. Statements containing these Simple commands are converted directly to SML. (Note: A goto statement may contain an unresolved reference if the specified line number refers to a statement further into the Simple program file; this is sometimes called a forward reference.)

When a goto statement is compiled with an unresolved reference, the SML instruction must be flagged to indicate that the second pass of the compiler must complete the instruction. The flags are stored in a 100-element array flags of type int in which each element is initialized to -1. If the memory location to which a line number in the Simple program refers is not yet known (i.e., it’s not in the symbol table), the line number is stored in array flags in the element with the same index as the incomplete instruction. The operand of the incomplete instruction is set to 00 temporarily. For example, an unconditional branch instruction (making a forward reference) is left as +4000 until the second pass of the compiler. The second pass will be described shortly.

Compilation of if/goto and let statements is more complicated than for other statements—they are the only statements that produce more than one SML instruction. For an if/goto statement, the compiler produces code to test the condition and to branch to another line if necessary. The result of the branch could be an unresolved reference. Each of the relational or equality operators can be simulated by using SML's branch zero and branch negative instructions (or possibly a combination of both).

For a let statement, the compiler produces code to evaluate an arbitrarily complex arithmetic expression involving integer variables and/or constants. Expressions should separate each operand and operator with spaces. Exercises 21.12 and 21.13 presented the infix-to-postfix conversion algorithm and the postfix evaluation algorithm used by compilers to evaluate expressions. Before proceeding with your compiler, you should complete each of these exercises. When a compiler encounters an expression, it converts the expression from infix notation to postfix notation, then evaluates the postfix expression.

How is it that the compiler produces the machine language to evaluate an expression containing variables? The postfix evaluation algorithm contains a “hook” where the compiler can generate SML instructions rather than actually evaluating the expression. To enable this “hook” in the compiler, the postfix evaluation algorithm must be modified to search the symbol table for each symbol it encounters (and possibly insert it), determine the symbol’s corresponding memory location and push the memory location (instead of the symbol) onto the stack. When an operator is encountered in the postfix expression, the two memory locations at the top of the stack are popped, and machine language for effecting the operation is produced by using the memory locations as operands. The result of each subexpression is stored in a temporary location in memory and pushed back onto the stack so the evaluation of the postfix expression can continue. When postfix evaluation is complete, the memory location containing the result is the only location left on the stack. This is popped, and SML instructions are generated to assign the result to the variable at the left of the let statement.

## Second Pass

The second pass of the compiler performs two tasks: Resolve any unresolved references and output the SML code to a file. Resolution of references occurs as follows:

- a) Search the flags array for an unresolved reference (i.e., an element with a value other than -1).
- b) Locate the object in array symbolTable containing the symbol stored in the flags array (be sure that the type of the symbol is ‘l’ for line number).
- c) Insert the memory location from field location into the instruction with the unresolved reference (remember that an instruction containing an unresolved reference has operand 00).
- d) Repeat Step a, (b) and (c) until the end of the flags array is reached.

After the repetition process is complete, the entire array containing the SML code is output to a disk file with one SML instruction per line. This file can be read by the Simpletron for execution (after the simulator is modified to read its input from a file). Compiling your first Simple program into an SML file and executing that file should give you a real sense of personal accomplishment.

## A Complete Example

The following example illustrates the complete conversion of a Simple program to SML as it will be performed by the Simple compiler. Consider a Simple program that inputs an integer and sums the values from 1 to that integer. The program and the SML instructions produced by the first pass of the Simple compiler are illustrated in Fig. 21.30. The symbol table constructed by the first pass is shown in Fig. 21.31.

| Simple program | SML location and instruction | Description |
| :--- | :--- | :--- |
| 5 rem sum 1 to x | none | rem ignored |
| 10 input x | 00 +1099 | read x into location 99 |
| 15 rem check y == x | none | rem ignored |
| 20 if y == x goto 60 | 01 +2098 | load y (98) into accumulator |
| | 02 +3199 | sub x (99) from accumulator |
| | 03 +4200 | branch zero to unresolved location |
| 25 rem increment y | none | rem ignored |
| 30 let y = y + 1 | 04 +2098 | load y into accumulator |
| | 05 +3097 | add 1 (97) to accumulator |
| | 06 +2196 | store in temporary location 96 |
| | 07 +2096 | load from temporary location 96 |
| | 08 +2198 | store accumulator in y |
| 35 rem add y to total | none | rem ignored |
| 40 let t = t + y | 09 +2095 | load t (95) into accumulator |
| | 10 +3098 | add y to accumulator |
| | 11 +2194 | store in temporary location 94 |
| | 12 +2094 | load from temporary location 94 |
| | 13 +2195 | store accumulator in t |
| 45 rem Loop y | none | rem ignored |
| 50 goto 20 | 14 +4001 | branch to location 01 |
| 55 rem output result | none | rem ignored |
| 60 print t | 15 +1195 | output t to screen |
| 99 end | 16 +4300 | terminate execution |

Fig. 21.30 | SML instructions produced after the compiler's first pass.

| Symbol | Type | Location |
| :--- | :--- | :--- |
| 5 | L | 00 |
| 10 | L | 00 |
| 'x' | V | 99 |
| 15 | L | 01 |

Fig. 21.31 | Symbol table for program of Fig. 21.30. (Part 1 of 2.)
