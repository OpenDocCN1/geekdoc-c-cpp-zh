
## Managing Input and Output Operations

### 4.1 INTRODUCTION

Reading, processing, and writing of data are the three essential functions of a computer program. Most programs take some data as input and display the processed data, known as information or results, on a suitable medium. So far we have seen two ways of providing data to the program variables. One is by way of assignment statement and the other is by the assignment statements such as x = 5; a = 0; and so on. The second method is to use the function scanf which can be used for data entry through the keyboard. We have used both the methods in our earlier example programs. For outputting results we have used extensively the function printf which sends results out to a terminal.

Unlike most high-level languages, C does not have any built-in input/output statements as part of its syntax. All input/output operations are carried out through function calls such as printf and scanf. There exist other functions than these more or less become standard I/O library and output operations in C. These functions are collectively known as the standard I/O library and we shall discuss some common I/O functions that can be used by many machines without any change. However, one should consult the system reference manual for exact details of these functions and also to see what other functions are available.

It may be recalled that we have included a statement #include <math.h>

in the Sample Program 5 in Chapter 1, where a math library function cos(x) has been used. This is to instruct the compiler to fetch the function cos(x) from the math library, and that is not a part of C language. Similarly, each program that uses a standard input/output function must contain the statement

```
#include <stdio.h>
```

at the beginning. However, there might be exceptions. For example, this is not necessary for the functions printf and scanf which have been defined as a part of the C language.

The file name stdio.h is an abbreviation for standard input-output header file. The instruction #include <stdio.h> tells the compiler to search for a file named stdio.h and place its contents at this point in the program. The contents of the header file become part of the source code when it is compiled.

### 4.2 READING A CHARACTER

The simplest of all input/output operations is reading a character from the 'standard input' (usually the keyboard) and writing it to the 'standard output' unit (usually the screen). Reading a single character can be done by using the function getchar. (This can also be done with the help of the scanf function which is discussed in Section 4.4). The getchar takes the following form:

```
variable_name = getchar();
```

variable_name is a valid C name that has been declared as char type. When this statement is encountered, the computer waits until a key is pressed and then assigns this character as value to getchar function. Since getchar is used on the right-hand side of an assignment statement, the character value of getchar is in turn assigned to the variable name on the left. For example

`char name; name = getchar();`

We assign the character 'H' to the variable name when we press the key H on the keyboard. Since getchar is a function, it requires a set of parentheses as shown.

### Example 4.1

The program in Fig. 4.1 shows the use of getchar function in an interactive environment.

The program displays a question of YES/NO type to the user and reads the user's response as a single character (Y or N). If the response is Y or y, it outputs the message My name is BUSY BEE

otherwise, outputs You are good for nothing

> VOICE: There is one line space between the input text and output message.

```
#include <stdio.h>
main()
{
 char answer;
 printf("Would you like to know my name?\n");
 printf("Type Y for YES and N for NO: ");
 answer = getchar(); /* .... Reading a character...*/
 if(answer == 'Y' || answer == 'y')
     printf("\n\nMy name is BUSY BEE\n");
 else
     printf("\n\nYou are good for nothing\n");
}
```

Output
```
Would you like to know my name?
Type Y for YES and N for NO: Y
My name is BUSY BEE.
Would you like to know my name?
Type Y for YES and N for NO: n
You are good for nothing
```

**Fig. 4.1 Use of getchar function to read a character from keyboard**

The getchar function may be called successively to read the characters contained in a line of text. For example, the following program segment reads characters from keyboard one after another until the 'Return' key is pressed.

```
char character;
character = ' ';
while(character != '\n')
{
    character = getchar();
}
```

> **WARNING**
> The getchar() function accepts any character keyed in. This includes RETURN and TAB. This means when we enter single character input, the newline character is waiting in the input queue after getchar() returns. This could create problems when we use getchar() in a loop interactively. A dummy getchar() may be used to 'eat' the unwanted newline character. We can also use the fflush function to flush out the unwanted characters.

> **NOTE:** We shall be using decision statements like if...if...else and while extensively in this chapter. They are discussed in detail in Chapters 5 and 6.

### Example 4.2

The program of Fig. 4.2 requests the user to enter a character and displays a message on the screen telling the user whether the character is an alphabet or digit, or any other special character.

This program receives a character from the keyboard and tests whether it is a letter or digit and prints out a message accordingly. These tests are done with the help of the following functions:

```
isalpha(character)
isdigit(character)
```

For example, isalpha assumes a value non-zero (TRUE) if the argument character contains an alphabet; otherwise it assumes 0 (FALSE). Similar is the case with the function isdigit.

```
#include <stdio.h>
#include <ctype.h>
main()
{
    char character;
    printf("Press any key\n");
    character = getchar();
    if (isalpha(character) > 0)/* Test for letter */
        printf("The character is a letter.");
    else
        if (isdigit(character) > 0)/* Test for digit */
            printf("The character is a digit.");
        else
            printf("The character is not alphanumeric.");
}
```

Output
```
Press any key
h
The character is a letter.
Press any key
5
The character is a digit.
Press any key
*
The character is not alphanumeric.
```

**Fig. 4.2 Program to test the character type**

C supports many other similar functions, which are given in Table 4.1. These character functions are contained in the file ctype.h and therefore the statement #include <ctype.h> must be included in the program.

**Table 4.1 Character Test Functions**

| Function | Test |
| :--- | :--- |
| isalnum(c) | Is c an alphanumeric character? |
| isalpha(c) | Is c an alphabetic character? |
| isdigit(c) | Is c a digit? |
| islower(c) | Is c lower case letter? |
| isprint(c) | Is c a printable character? |
| ispunct(c) | Is c a punctuation mark? |
| isspace(c) | Is c a white space character? |
| isupper(c) | Is c an upper case letter? |

### 4.3 WRITING A CHARACTER

Like getchar, there is an analogous function putchar for writing characters one at a time to the terminal. It takes the form as shown below:

```
putchar (variable_name);
```

where variable_name is a type char variable containing a character. This statement displays the character contained in the variable_name at the terminal. For example, the statements

```
answer = 'Y';
putchar (answer);
```

will display the character Y on the screen. The statement

```
putchar ('\n');
```

would cause the cursor to move to the beginning of the next line.

### Example 4.3

A program that reads a character from keyboard and then prints it in reverse case is given in Fig. 4.3. That is, if the input is upper case, the output will be lower case and vice versa.

The program uses three new functions: islower, toupper, and tolower. The function islower is a conditional function and takes the value TRUE if the argument is a lowercase alphabet, otherwise takes the value FALSE. The function toupper converts the lowercase argument into an uppercase alphabet while the function tolower does the reverse.

```
#include <stdio.h>
#include <ctype.h>
main()
{
 char alphabet;
 printf("Enter an alphabet");
 putchar('\n'); /* move to next line */
 alphabet = getchar();
 if (islower(alphabet))
    putchar(toupper(alphabet));/* Reverse and display */
 else
    putchar(tolower(alphabet)); /* Reverse and display */
}
```

Output
```
Enter an alphabet
a
A
Enter an alphabet
Q
q
Enter an alphabet
z
Z
```

**Fig. 4.3 Reading and writing of alphabets in reverse case**

### 4.4 FORMATTED INPUT

Formatted input refers to an input data that has been arranged in a particular format. For example, consider the following data:

```
15.75 123 John
```

This line contains three pieces of data, arranged in a particular form. Such data has to be read conforming to the format of its appearance. For example, the first part of the data should be read into a variable float, the second into int, and the third part into char. This is possible in C using the scanf function. (scanf means scan formatted).

We have already used this input function in a number of examples. Here, we shall explore all of the options that are available for reading the formatted data with scanf function. The general form of scanf is

```
scanf ('control string', arg1, arg2, ....., argn);
```

The control string specifies the format in which the data is to be entered and the arguments arg1, arg2, .... argn specify the address of locations where the data is stored. Control string and arguments are separated by commas.

Control string (also known as format string) contains field specifications, which direct the interpretation of input data. It may include:

- Field (or format) specifications, consisting of the conversion character %, a data type character (or type specifier), and an optional number, specifying the field width.
- Blanks, tabs, or newlines.
- Blanks, tabs and newlines are ignored. The data type character indicates the type of data that is to be assigned to the variable associated with the corresponding argument. The field width specifier is optional. The discussions that follow will clarify these concepts.
