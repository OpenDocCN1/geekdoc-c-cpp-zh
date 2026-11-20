+   Now write SML programs to accomplish each of the following tasks:
+   a) Use a sentinel-controlled loop to read 10 positive numbers. Compute and display their sum.
+   b) Use a counter-controlled loop to read seven numbers, some positive and some negative, and compute and display their average.
+   c) Read a series of numbers, and determine and display the largest number. The first number read indicates how many numbers should be processed.

# 7.37 (Computer Simulator)

In this problem, you're going to build your own computer. No, you'll not be soldering components together. Rather, you'll use the powerful technique of software-based simulation to create an object-oriented software model of the Simpletron of Exercise 7.36. Your Simpletron simulator will turn the computer you're using into a Simpletron, and you'll actually be able to run, test and debug the SML programs you wrote in Exercise 7.36.

```
*** Welcome to Simpletron! ***
*** Please enter your program one instruction ***
*** (or data word) at a time. I will display ***
*** the location number and a question mark (?). ***
*** You then type the word for that location. ***
*** Type -99999 to stop entering your program. ***
```

Your application should simulate the memory of the Simpletron with a one-dimensional array memory that has 100 elements. Now assume that the simulator is running, and let's examine the dialog as we enter the program of Fig. 7.35 (Exercise 7.36):

+   00 ? +1009
+   01 ? +1010
+   02 ? +2009
+   03 ? +3107
+   04 ? +2107
+   05 ? +1109
+   06 ? +4300
+   07 ? +1110
+   08 ? +4300
+   09 ? +3100
+   10 ? +4000
+   11 ? -99999

Your program should display the memory location followed by a question mark. Each value to the right of a question mark is input by the user. When the sentinel value -99999 is input, the program should display the following:

```
*** Program loading completed ***
*** Program execution begins ***
```

The SML program has now been placed (or loaded) in array memory. Now the Simpletron executes the SML program. Execution begins with the instruction in location 00 and, as in Java, continues sequentially, unless directed to some other part of the program by a transfer of control.

Use the variable accumulator to represent the accumulator register. Use the variable instructionCounter to keep track of the location in memory that contains the instruction being performed. Use the variable operationCode to indicate the operation currently being performed (i.e., the left two digits of the instruction word). Use the variable operand to indicate the memory location on which the current instruction operates. Thus, operand is the rightmost two digits of the instruction currently being performed. Do not execute instructions directly from memory. Rather, transfer the next instruction to be performed from memory to a variable called instructionRegister. Then pick off the left two digits and place them in operationCode, and pick off the right two digits and place them in operand. When the Simpletron begins execution, the special registers are all initialized to zero.