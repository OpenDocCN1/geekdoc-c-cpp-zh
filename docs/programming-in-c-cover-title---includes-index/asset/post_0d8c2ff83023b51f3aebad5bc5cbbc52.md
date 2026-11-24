

c. In unbuffered input, the given input is immediately transferred to the program without waiting for the Enter key to be pressed.

d. The difference between buffered and unbuffered input is depicted in Figure 6.3.

![](img/3d14756609e8eafda95ec23c7624d706_364_0.png)

### Figure 6.3 | Unbuffered and buffered input

e. The examples of buffered input functions are scanf, getchar and gets function.

f. The examples of unbuffered input functions are getch and getche function.

g. Program 6-12 can be rewritten using the unbuffered input function getche as in Program 6-14.

| Line | Prog 6-14.c | Output window |
| :--- | :--- | :--- |
| 1 | //Iterative use of getche function to read a string | Enter a line of text: |
| 2 | #include<stdio.h> | We can change our destiny!! |
| 3 | #include<conio.h> | The text you entered is: |
| 4 | main() | We can change our destiny!! |
| 5 | { | Remarks: |
| 6 | char line[50]; | • The prototype of the header file conio.h is present in the header file conio.h |
| 7 | int i=0; | |
| 8 | printf("Enter a line of text:\n"); | • The sentinel value to be used for unbuffered input functions like getche is '\r', i.e. carriage return character instead of '\n', i.e. new line character that is used for buffered input functions |
| 9 | while((ch=getche())!='\r') | |
| 10 | line[i++]=ch; | |
| 11 | line[i]='\0'; | |
| 12 | printf("\nThe text you entered is:\n%s" line); | |
| 13 | } | |

### Program 6-14 | A program to illustrate the use of the getche function to read a string

## 6.5 Printing Strings on the Screen

The methods that can be used to print strings on the screen are as follows:

- 1. Using printf function: The printf function can be used to print a string literal constant, the contents of a character array and the contents of the memory locations pointed by a character pointer on the screen in two different ways:

- a. Without using format specifier: The printf function can print strings onto the screen without using any format specifier. The code snippet in Program 6-15 illustrates this use.

| Line | Prog 6-15.c | Output window |
|---|---|---|
| 1 | //Printing a string with the help of printf function without using any | HelloDearReaders!! |
| 2 | //format specifier | Remarks: |
| 3 | #include<stdio.h> | • The first argument of the printf function must be of type const char* |
| 4 | #include | • A string literal constant and a string variable name refer to const char* |
| 5 | { | • Hence, the usage of the printf function as done in line numbers 8, 9 and 10 is perfectly valid |
| 6 | char str[20]="Readers!!"; //Array holding string | |
| 7 | char *ptr="Dear"; //Character pointer pointing to a string | |
| 8 | printf("Hello"); // Printing string literal constant | |
| 9 | printf(ptr); // Printing string pointed to by a character pointer | |
| 10 | printf(str); // Printing contents of character array | |
| 11 | } | |

### Program 6-15 | A program to illustrate the use of the printf function without a format specifier to print strings

The important points about this type of usage are as follows:

- i. The first argument of the printf function must be of const char* type. Since the string variable name and the string literal constant implicitly decompose into const char*, this type of usage is perfectly valid.

- ii. This type of usage however has a limitation that the contents of only one character array or the contents pointed by only one character pointer can be printed at a time.

- b. Using %s format specifier: The second way to print the strings on the screen is by using the printf function along with the %s format specifier. The code snippet in Program 6-16 illustrates this use.

| Line | Prog 6-16.c | Output window |
|---|---|---|
| 1 | //Printing strings by using printf function along with %s | HelloDearReaders!! |
| 2 | //format specifier | Remarks: |
| 3 | #include<stdio.h> | • %s specifier is used to print a string literal, the contents of a character array and a string literal pointed to by a character pointer |
| 4 | #include | • Two or more strings can be printed by a single call to the printf function having multiple %s specifiers |
| 5 | { | |
| 6 | char str[20]="Readers!!"; | |
| 7 | char *ptr="Dear"; | |
| 8 | printf("%s%s%s","Hello", ptr,str); | |
| 9 | } | |

### Program 6-16 | A program to illustrate the use of the printf function along with %s specifier to print strings

This type of usage has an advantage that two or more strings can be printed by a single call to the printf function having multiple %s specifiers.

- 2. Iteratively printing a string's constituent characters: A string can be printed by iteratively printing its constituent characters. They can be printed either by using the putchar function or by using the putc function. The prototype of the putchar function is int putchar(int c); and is present in the header file stdio.h. The prototype of the putc function is int putc(int c); and is present in the header file conio.h. The code snippet in Program 6-17 prints the strings by using these functions.

| Line | Prog 6-17.c | Output window |
|---|---|---|
| 1 | //Printing string by iteratively printing its constituent characters | HelloDearReaders!! |
| 2 | #include<stdio.h> | Remark: |
| 3 | #include<conio.h> | • A character can also be printed by using the printf function and the %c format specifier as shown in line number 10 |
| 4 | main() | |
| 5 | { | |
| 6 | char str[20]="Hello"; | |
| 7 | char *ptr="Dear"; | |
| 8 | int i=0,j=0; | |
| 9 | while(str[i]!='\0') | |
| 10 | putchar(str[i++]); | |
| 11 | while(*ptr!='\0') | |
| 12 | putchar(*ptr++); | |
| 13 | while(*(Readers++)!='\0') | |
| 14 | { | |
| 15 | putchar(*("Readers!!"+j)); | |
| 16 | j++; | |
| 17 | } | |
| 18 | } | |

### Program 6-17 | A program to illustrate the printing of a string by printing its constituent characters

- 3. Using puts function: Another convenient way to print the strings on the screen is by using the puts function. The prototype of the puts function is int puts(const char *); and is available in the stdio.h header file. The puts function prints the string on the screen and returns the number of characters printed. The code snippet in Program 6-18 illustrates the use of the puts function to print strings.

| Line | Prog 6-18.c | Output window |
|---|---|---|
| 1 | //Use of puts function to print a string | Hello |
| 2 | #include<stdio.h> | Dear |
| 3 | main() | Readers!! |
| 4 | { | Remarks: |
| 5 | char str[20]="Readers!!"; | • The argument to the puts function can be a string literal constant or a character array or a character pointer pointing to a string |
| 6 | char *ptr="Dear"; | |
| 7 | puts("Hello"); | |
| 8 | puts(ptr); | |
| 9 | puts(str); | • The puts function prints the string and places a new line character after the string |
| 10 | } | |

### Program 6-18 | A program to illustrate the use of the puts function to print a string

The important points about the usage of the puts function are as follows:

- i. It has a limitation that only one string can be printed at one time.

- ii. The difference between the puts function and the printf function is that the puts function places a new line character after printing the string, whereas the printf function does not. Compare the outputs of Programs 6-15 and 6-18.

## 6.6 Importance of Terminating Null Character

The terminating null character in strings is very important. Every string operation checks the presence of the null character to determine the end of a string. Consider the piece of code snippet in Program 6-19 that illustrates the importance of terminating a null character in strings.

| Line | Prog 6-19.c | Output window |
| :--- | :--- | :--- |
| 1 | //Importance of terminating null character | The string is Hello |
| 2 | #include<stdio.h> | Its length is 10 |
| 3 | #include<string.h> | |
| 4 | #include<conio.h> | Remarks: |
| 5 | main() | • The printf function and the puts function print the characters starting from the memory location pointed by its argument till the terminating null character is encountered |
| 6 | { | • In line number 6, the character array str is initialized with a list of characters and the null character is not explicitly placed at its end |
| 7 | char str[5]={'H','e','l','l','o'}; | • If a character array is not terminated with a null character, the output of the strlen function would be indeterminate and depends upon where the null character is present in the memory |
| 8 | printf("The string is %c"); | • Thus, the puts function in line number 8 while printing str gives garbage (any arbitrary value) as it starts printing from the memory location pointed to by its argument (i.e. 4000) and keeps on printing till a terminating null character is encountered |
| 9 | puts(str); | • The number of garbage characters in the output depends upon where the first null character is encountered in the memory |
| 10 | printf("Its length is %d",strlen(str)); | • Executing the same code at different times or on different machines may give different outputs (i.e. Hello followed by different and/or different number of garbage characters) |
| | | • The strlen function determines the length of the string by counting the number of characters in the string starting from the memory location pointed to by its argument till the null character is encountered. The terminating null character is not counted while determining the length of a string |
| | Memory contents | |
| | str | |
| | [H] [e] [l] [l] [o] [\0] | |
| | 4000 .................... 4010 | |

