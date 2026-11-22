> #define Directive for Creating Constant Macros
> 
> SYNTAX: #define NAME value
> 
> EXAMPLES: #define MILES_PER_KM 0.62137
> #define PI 3.141593
> #define MAX_LENGTH 100
> 
> INTERPRETATION: The C preprocessor is notified that it is to replace each use of the identifier NAME by value. C program statements cannot change the value associated with NAME.

# Function main

The two-line heading

```
int
main(void)
```

marks the beginning of the main function where program execution begins. Every C program has a main function. The remaining lines of the program form the body of the function, which is enclosed in braces: { , }.

> declarations the part of a program that tells the compiler the names of memory cells in a program
> 
> executable statements program lines that are converted to machine language instructions and executed by the computer

A function body has two parts: declarations and executable statements. The declarations tell the compiler what memory cells are needed in the function (for example, miles and kms in Fig. 2.1). To create this part of the function, the programmer uses the problem data requirements identified during problem analysis. The executable statements (derived from the algorithm) are translated into machine language and later executed.

The main function contains punctuation and special symbols (*, =). Commas separate items in a list, a semicolon appears at the end of several lines, and braces ({ , }) mark the beginning and end of the body of function main.

> main Function Definition
> 
> SYNTAX: int
> main(void)
> {
> function body
> }
> 
> (continued)