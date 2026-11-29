```
*** (or data word) at a time into the input ***
*** text field. I will display the location ***
*** number and a question mark (?). You then ***
*** type the word for that location. Enter ***
*** type the floor for that location. Enter ***
*** -99999 to stop entering your program. ***
```

Your app should simulate the memory of the Simpltron with a one-dimensional array memory of 100 elements. Now assume that the simulator is running, and let's examine the dialog as we enter the program of Fig. 8.33 (Exercise 8.31):

```
00 ? +1009
01 ? +0100
02 ? +2009
03 ? +3100
04 ? +2107
05 ? +1109
06 ? +4300
07 ? +1110
08 ? +4300
09 ? +4300
10 ? +4000
11 ? -99999
```

Your program should display the memory location followed by a question mark. Each of the values to the right of a question mark is input by the user. When the sentinel value -99999 is input, the program should display the following:

```
*** Program loading completed ***
*** Program execution begins ***
```

The SML program has now been placed (or loaded) in array memory. Now the Simpltron executes the SML program. Execution begins with the instruction in location 00 and, as in C, continues sequentially, unless directed to some other part of the program by a transfer of control.

Use variable accumulator to represent the accumulator register. Use variable instructionCounter to keep track of the location in memory that contains the instruction being performed. Use variable operationCode to indicate the operation currently being performed (i.e., the left two digits of the instruction word). Use variable operand to indicate the memory location on which the current instruction operates. Thus, operand is the rightmost two digits of the instruction currently being performed. Do not execute instructions directly from memory. Rather, transfer the next instruction to be performed from memory to a variable called instructionRegister. Then "pick off" the left two digits and place them in operationCode, and "pick off" the right two digits and place them in operand. When the Simpltron begins execution, the special registers are all initialized to zero.

Now, let's "walk through" execution of the first SML instruction, +1009 in memory location 00. This procedure is called an instruction execution cycle.

The instructionCounter tells us the location of the next instruction to be performed. We fetch the contents of that location from memory by using the C# statement

```
instructionRegister = memory[instructionCounter];
```

The operation code and the operand are extracted from the instruction register by the statements

```
operationCode = instructionRegister / 100;
operand = instructionRegister % 100;
```

Now the Simpltron must determine that the operation code is actually a read (versus a write, a load, or whatever). A switch differentiates among the 12 operations of SML. In the switch statement, the behavior of various SML instructions is simulated as shown in Fig. 8.34. We discuss branch instructions shortly and leave the others to you.