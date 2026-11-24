This type of language relies on software tools to automate some of the tasks of the programmer. A program called an **assembler** translates the symbolic assembly language code to binary machine code. For example, let’s say that the first instruction in the program of Figure 1.2 reads:

```
LD R1, FIRST
```

in assembly language. The mnemonic symbol LD (short for “load”) translates to the binary opcode 0010 seen in line 1 of Figure 1.2. The symbols R1 and FIRST translate to the register number 001 and the data address offset 0000000100, respectively. After translation, another program, called a **loader**, automatically loads the machine code for this instruction into computer memory.

Programmers also used a pair of new input devices—a keypunch machine to type their assembly language codes and a card reader to read the resulting punched cards into memory for the assembler. These two devices were the forerunners of today’s software text editors. These new hardware and software tools made it much easier for programmers to develop and modify their programs. For example, to insert a new line of code between two existing lines of code, the programmer now could put a new card into the keypunch, enter the code, and insert the card into the stack of cards at the appropriate position. The assembler and loader would then update all of the address references in the program, a task that machine language programmers once had to perform manually. Moreover, the assembler was able to catch some errors, such as incorrect instruction formats and incorrect address calculations, which could not be discovered until run time in the pre-assembler era.

Figure 1.3 shows the machine language program of Figure 1.2 after it has been “disassembled” into the LC-3 assembly language. It is now possible for a human being to read what the program does. The program adds the numbers in the variables FIRST and SECOND and stores the result in the variable SUM. In this code, the symbolic labels FIRST, SECOND, and SUM name memory locations containing data, the labels R1, R2, and R3 name machine registers, and the labels LD, ADD, ST, and HALT name opcodes. The program is also commented (the text following each semicolon) to clarify what it does for the human reader.

```
.ORIG x3000 ; Address (in hexadecimal) of the first instruction
LD R1, FIRST ; Copy the number in memory location FIRST to register R1
LD R2, SECOND ; Copy the number in memory location SECOND to register R2
ADD R3, R2, R1 ; Add the numbers in R1 and R2 and place the sum in register R3
ST R3, SUM ; Copy the number in R3 to memory location SUM
HALT ; Halt the program
FIRST .FILL #5 ; Location FIRST contains decimal 5
SECOND .FILL #6 ; Location SECOND contains decimal 6
SUM .BLKW #1 ; Location SUM (contains 0 by default)
.END ; End of program
```

Figure 1.3 An assembly language program that adds two numbers

Although the use of mnemonic symbols represents an advance on binary machine codes, assembly language still has some shortcomings. The assembly language code in Figure 1.3 allows the programmer to represent the abstract mathematical idea, “Let FIRST be 5, SECOND be 6, and SUM be FIRST + SECOND” as a sequence of human-readable machine instructions. Many of these instructions must move