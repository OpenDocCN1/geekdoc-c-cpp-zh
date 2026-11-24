
The printf on UNIX supports another nice feature that allows for variable field width or precision. For instance

```
printf("%*.*s\n", w, d, string);
```

prints the first d characters of the string in the field width of w. This feature comes in handy for printing a sequence of characters. Example 8.5 illustrates this.

### Example 8.5 Write a program using for loop to print the following output:

![](img/acff8e5ea467309778ced9af87769659_125_0.png)

The outputs of the program in Fig. 8.5, for variable specifications %12.*s, %*.*s and %-*s are shown in Fig. 8.6, which further illustrates the variable field width and precision specifications.

```
Program
main()
{
int c, d;
char string[] = "CProgramming";
printf("\n\n");
printf("----------------\n");
for(c = 0; c < 11; c++)
{
d = c + 1;
printf("%-12.*s\n", d, string);
}
printf("\n----------------\n");
for(c = 11; c > 0; c--)
{
d = c + 1;
printf("%-12.*s\n", d, string);
}
printf("\n----------------\n");
}
```

### Output

![](img/acff8e5ea467309778ced9af87769659_125_1.png)

Fig. 8.5 Illustration of variable field specifications by printing sequences of characters

![](img/acff8e5ea467309778ced9af87769659_125_2.png)

| (a) %12.*s | (b) %.*s | (c) %*.1s |
|---|---|---|
| *CProgramm | CProgramm | C |
| CProgrammi | CProgrammi | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammin | C |
| CProgrammin | CProgrammi | C |
| CProgrammin | CProgrammi | C |
| CProgrammin | CProgram | C |
| CProgrammin | CProgr | C |
| CProgra | CProg | C |
| CProgr | CPro | C |
| CProg | CP | C |
| CPro | CP | C |
| CP | C | C |
| C | | C |

Fig. 8.6. Further illustrations of variable specifications

## Using putchar and puts Functions

Like getchar, C supports another character handling function putchar to output the uses of character variables. It takes the following form:

```
char ch = 'A';
putchar (ch);
```

The function putchar requires one parameter. This statement is equivalent to:

```
printf("%c", ch);
```

We have used putchar function in Chapter 4 to write characters to the screen. We can use this function repeatedly to output a string of characters stored in an array using a loop. Example:

```
char name[6] = "PARIS";
for (i=0; i<=5; i++)
    putchar(name[i]);
putchar('\n');
```

Another and more convenient way of printing string values is to use the function puts declared in the header file <stdio.h>. This is a one parameter function and invoked as under:

```
puts ( str );
```

where str is a string variable containing a string value. This prints the value of the string variable str and then moves the cursor to the beginning of the next line on the screen. For example, the program segment

```
char line [80];
gets (line);
puts (line);
```

reads a line of text from the keyboard and displays it on the screen. Note that the syntax is very simple compared to using the scanf and printf statements.

## 8.5 ARITHMETIC OPERATIONS ON CHARACTERS

C allows us to manipulate characters the same way we do with numbers. Whenever a character constant or character variable is used in an expression, it is automatically converted into an integer value by the system. The integer value depends on the local character set of the system.

To write a character in its integer representation, we may write it as an integer. For example, if the machine uses the ASCII representation, then,

```
x = 'a';
printf("%d\n",x);
```

will display the number 97 on the screen.

It is also possible to perform arithmetic operations on the character constants and variables. For example,

```
x = 'z'-1;
```

is a valid statement. In ASCII, the value of 'z' is 122 and therefore, the statement will assign the value 121 to the variable x.

We may also use character constants in relational expressions. For example, the expression

```
ch >= 'A' && ch <= 'Z'
```

would test whether the character contained in the variable ch is an upper-case letter.

We can convert a character digit to its equivalent integer value using the following relationship:

```
x = character - '0';
```

where x is defined as an integer variable and character contains the character digit. For example, let us assume that the character contains the digit '7',

```
x = ASCII value of '7' - ASCII value of '0'
= 55 - 48
= 7
```

The C library supports a function that converts a string of digits into their integer values. The function takes the form

```
x = atoi(string);
```

x is an integer variable and string is a character array containing a string of digits. Consider the following segment of a program:

```
number = "1988";
year = atoi(number);
```

number is a string variable which is assigned the string constant "1988". The function atoi converts the string "1988" (contained in number) to its numeric equivalent 1988 and assigns it to the integer variable year. String conversion functions are stored in the header file <stdlib.h>.

### Example 8.6

Write a program which would print the alphabet set a to z and A to Z in decimal and character form.

The program is shown in Fig. 8.7. In ASCII character set, the decimal numbers 65 to 90 represent upper case alphabets and 97 to 122 represent lower case alphabets. The values from 91 to 96 are excluded using an if statement in the for loop.

```
Program
{
main()
{
char c;
printf("\n\n");
for (c = 65 ; c <= 122 ; c = c + 1 )
{
if ( c > 90 && c < 97 )
continue;
printf("%4d - %c ", c, c);
}
printf("\n");
}
```

Output
65 - A | 66 - B | 67 - C | 68 - D | 69 - E | 70 - F
71 - G | 72 - H | 73 - I | 74 - J | 75 - K | 76 - L
77 - M | 78 - N | 79 - O | 80 - P | 81 - Q | 82 - R
83 - S | 84 - T | 85 - U | 86 - V | 87 - W | 88 - X
89 - Y | 90 - Z | 97 - a | 98 - b | 99 - c | 100 - d
101 - e | 102 - f | 103 - g | 104 - h | 105 - i | 106 - j
107 - k | 108 - l | 109 - m | 110 - n | 111 - o | 112 - p
113 - q | 114 - r | 115 - s | 116 - t | 117 - u | 118 - v
119 - w | 120 - x | 121 - y | 122 - z

Fig. 8.7 Printing of the alphabet set in decimal and character form

## 8.6 PUTTING STRINGS TOGETHER

Just as we cannot assign one string to another directly, we cannot join two strings together by the simple arithmetic addition. That is, the statements such as

```
string3 = string1 + string2;
string2 = string1 + "hello";
```

are not valid. The characters from string1 and string2 should be copied into the string3 one after the other. The size of the array string3 should be large enough to hold the total characters.

The process of combining two strings together is called concatenation. Example 8.7 illustrates the concatenation of three strings.

### Example 8.7

The names of employees of an organization are stored in three arrays, namely first_name, second_name, and last_name. Write a program to concatenate the three parts into one string to be called name.

The program is given in Fig. 8.8. Three for loops are used to copy the three strings. In the first loop, the characters contained in the first_name are copied into the variable name until the null character is reached. The null character is not copied; instead it is replaced by a space by the assignment statement

```
name[i] = ' ' ;
```

Similarly, the second_name is copied into name, starting from the column just after the space created by the above statement. This is achieved by the assignment statement

```
name[i+j+1] = second_name[j];
```

If first_name contains 4 characters, then the value of i at this point will be 4 and therefore the first character from second_name will be placed in a fifth cell of name. Note that we have stored a space in the fourth cell.

In the same way, the statement

```
name[i+j+k+2] = last_name[k];
```

is used to copy the characters from last_name into the proper locations of name.

At the end, we place a null character to terminate the concatenated string name. In this example, it is important to note the use of the expressions i+j+1 and i+j+k+2.

```
Program
main()
{
int i, j, k ;
char first_name[10] = { "VISWANATH" } ;
char second_name[10] = { "PRATAP" } ;
char last_name[10] = { "SINGH" } ;
char name[30] ;
/* Copy first_name into name */
for ( i = 0 ; first_name[ i ] != '\0' ; i++ )
name[i] = first_name[i] ;
/* End first_name with a space */
name[i] = ' ' ;
/* Copy second_name into name */
for ( j = 0 ; second_name[ j ] != '\0' ; j++ )
name[i+j+1] = second_name[j] ;
/* End second_name with a space */
```
