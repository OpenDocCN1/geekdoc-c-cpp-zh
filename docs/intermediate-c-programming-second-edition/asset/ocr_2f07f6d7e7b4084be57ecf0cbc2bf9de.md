rooms the house will have: this is surely terrible. It is good practice to think about the solution, write down the steps, and explain the thinking process in comments.

In addition to explaining the steps, comments are needed to explain specifics of how the program works: what is required of the function's arguments, and what the return result means. Linux manual pages are good examples. Consider the manual page for the `fgets` function:

```
```c
char *fgets(char *s, int size, FILE *stream);
```
```

fgets() reads in at most one less than size characters from stream and stores them into the buffer pointed to by s. Reading stops after an EOF or a newline. If a newline is read, it is stored into the buffer. A terminating null byte ('\0') is stored after the last character in the buffer.

fgets() return s on success, and NULL on error or when end of file occurs while no characters have been read.

This explains the arguments, the behavior of the function, and the return value.

A common mistake is to repeat information that is obvious from the syntax. The following comment is unnecessary:

```
```c
// This function has two arguments (integers).
// The function returns an integer.
int func(int a, int b);
```
```

In contrast, the following example shows comments with useful information unavailable by reading the code.

```
```c
// The function returns
// 1 if a > b
// 0 if a == b
// -1 if a < b
int func(int a, int b);
```
```

Comments should provide information unavailable from the syntax. Comments are important when explaining complex concepts. The following comment describes the steps:

```
```c
// 1. open input file
// 2. count the number of lines
// 3. allocate memory
// 4. return to the beginning of the file
```
```

Writing good comments takes practice. It is helpful to read others' code and see what comments are useful, and what are merely distractions. This is also important for your own code. If you read a program written six months ago, can you understand it easily? If the meaning is not apparent, then the comments can be improved. With practice, comments become a good way to further understand your code by testing your ability to explain it. This, in turn, helps catch subtle problems, and also helps you generate good test cases. Good comments augment carefully chosen variable names and clear syntax. Doing this shows that you have thought deeply about the program.

This chapter provides some strategies for writing correct programs. With these strategies, you can have a systematic way to prevent, detect, and remove bugs.