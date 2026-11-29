
- 83. What is the application of structures?
- 84. What is the application of unions?
- 85. What is the use of bit-field?

## Files

- 86. What is the difference between EOF and End Of File?
- 87. What is the difference between “w” and “w+”?
- 88. What are the different types of files?
- 89. What are the different modes of file opening?
- 90. What is the main difference between fseek and lseek?
- 91. What is the difference between file and directory?
- 92. What is file system?
- 93. What are the active file pointers in C?
- 94. What is the maximum size of a file?
- 95. What is the difference between file and FILE?

## Command Line Arguments

- 96. What is the use of a command line argument?
- 97. How are “main(void)” and “main(int)” different?
- 98. Explain c and v in argc and argv with their purpose.
- 99. How can we redirect the output of one program as input of another program?
- 100. What is the application of environment vector in command line argument?

## 1. Tips & Tricks

### DATA TYPES / CONSTANTS AND VARIABLES

- 1. Data will be stored in memory in ABCD or DCBA format that depends on Endianness of the system.
- 2. In Little-endian systems data is stored in DCBA order.
- 3. In big-endian data is stored in ABCD order.
- 4. Cycle is present in integer and character data type but is not present in float or double types.
- 5. Increment the value of a float or double variable beyond its maximum range that is +INF and beyond it minimum range is -INF.
- 6. The minimum octal character constant is ‘000’ and maximum octal character constant is ‘377’.
- 7. Float data is always stored in memory in mantissa and exponent format.
- 8. Enum data type creates a sequence set of integral constants.
- 9. There is no cycle present in enum data type.
- 10. BCPL is a type-less language.
- 11. When a language is able to produce a new data type it is called extensibility.
- 12. Typedef creates a new name but does not create a new type.
- 13. The process of byte ordering is known as endianness.
- 14. 32 bits recurring binary of a float is always lesser than 64 bits recurring binary of a float.
- 15. Unsigned modifier always makes double the range of a type.
- 16. All constants in C are R value category of objects.
- 17. Constant variables, array name and function name; enum constants are Rvalue category of objects and they should always be placed in the right side of an equal-to operator.
- 18. All escape sequence characters are octal character constants.
- 19. The size of the null string constant is 1 byte.
- 20. ‘\0’ is null character constant whose ASCII value is 0.
- 21. Void type is used in three different places, such as:
  - No argument to a function
  - No Return type
  - Generic Pointer
- 22. The number of constants and variables in C are equal.
- 23. Size of integer type depends on compiler or wordlength of the processor.
- 24. Float follows 23 bits mantissa, 8 bits exponent and 1 bit sign, but double follows 52 bits mantissa, 11 bits exponent and 1 bit sign.
- 25. C Language supports 256 characters. Out of them 127 are ASCII (26+26 alphabets, 10 digits, 32 special characters, 33 control characters) and 129 are Extended ASCII characters.
- 26. Every variable and function allocates memory in load time and run time, but how much memory will be allocated and where will be allocated that is decided during compile and linking time.

## OPERATORS

- 1. Precedence and associativity of an operator is only implemented if expression is represented in INFIX notation.
- 2. Precedence decides which operation will be performed first in an expression.
- 3. Associativity decides the order of evaluation (left to right or right to left) if more than one operator enjoys same precedence.
- 4. The operator which requires three operands is called ternary operator.
- 5. ? : is a conditional ternary operator.
- 6. Associativity of a comma ( , ) operator is left to right.
- 7. # is a string forming operator that converts a non-string data to string and is used only in preprocessor directives.
- 8. There is no operator in C to calculate the power of a number.
- 9. Bit-wise operators only work in integral type but does not work in float type data.
- 10. Return value of relational and logical operators is 0 or 1.
- 11. x++ and ++x both are always same.
- 12. If ++ or -- operators occur more than once, then the first two make a pair and are evaluated, then the result is added in next, then next, and so on

## CONTROL STRUCTURES

- 1. Hanging if is not allowed in C.
- 2. The if statement is used for checking range and the yes/no problem.
- 3. else is the optional part of if.
- 4. Execution of switch case starts from the match case.
- 5. Use break to prevent the falling of control from one case to another case.
- 6. If none of the cases are satisfied then default case will be satisfied.
- 7. Case character only can be integral constant.
- 8. Switch case only checks integers and not float.
- 9. Continue can not be the part of the switch case.
- 10. Switch without case is of no use (no output no error).
- 11. Duplicate case is not allowed in C.
- 12. Switch case is the replacement of if...else statement.
- 13. Switch case is used for selection control statement.
- 14. Loop counter can be int, char and float.
- 15. If loop counter is not initialized in a loop, that is called odd loop.
- 16. Loop is an alternate of function recursion and function recursion is an alternate of loop.
- 17. for loop is suitable for finite loop, while loop is suitable for unknown loop and do while loop is suitable for looping at least once.
- 18. loop counter has its own block scoping.
- 19. Drop all the parts of `for` loop makes it an infinite loop but drops all part of `while` and `do while` loop and it gives an error.
- 20. `break` in loop transfers control outside the loop.
- 21. `continue` transfers the control to the beginning of loop.
- 22. If loop counter exceeds its range, it will be an infinite loop.
- 23. Every loop has a start value, step value and stop value.
- 24. If loop loses its step value, it will be an infinite loop.
- 25. Loop is used for software delay and repeating some part of the C program.
- 26. Loop is faster than function recursion.
- 27. Only one statement falls under the default scope of the control structure.

## POINTERS

- 1. When a pointer refers to 0 (zero) address, it is called null pointer.
- 2. Generic pointer can not be dereference.
- 3. Arithmetic is not allowed in generic pointer.
- 4. Return type of `malloc` and `calloc` function is generic pointer.
- 5. Address + 1 = next address of its type.
- 6. When a pointer refers an invalid address, then it is called wild pointer.
- 7. When a pointer loses reference, it is called memory leak.
- 8. Size of a pointer in gcc is 4 bytes.
- 9. In TC, when a pointer works within 64KB memory, then it is called near pointer. But when the pointer works beyond 64KB memory, then it is called far pointer.
- 10. Dereferencing to a wild pointer is called core dump.
- 11. When the pointer address becomes invalid in a program, then it is called dangling pointer.
- 12. Function name and array name are known as constant pointers.
- 13. When more than one pointers refer to the same location and one of them modifies the resource, at the same time others are waiting, then that pointer must be a restrict pointer.
- 14. Dynamic memory allocation is possible using pointer.
- 15. Random Access of any memory cell of a variable will use pointer.
- 16. A function can be called or invoke using a function pointer.
- 17. Dereferencing to a null pointer is known as null pointer assignment.

## ARRAYS

- 1. An array is a variable which only holds similar types of data elements.
- 2. Array is used to prepare a list.
