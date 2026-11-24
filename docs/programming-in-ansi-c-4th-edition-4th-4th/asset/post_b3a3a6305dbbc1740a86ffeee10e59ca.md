
The address array is created in memory as shown below:

![](img/acff8e5ea467309778ced9af87769659_122_0.png)

Note that the unused locations are filled with garbage.

If we want to read the entire line 'NEW YORK', then we may use two character arrays of appropriate sizes. That is,

```c
char adr1[5], adr2[5];
scanf("%s %s", adr1, adr2);
```

with the line of text

NEW YORK

will assign the string 'NEW' to adr1 and 'YORK' to adr2.

### Example 8.1 Write a program to read a series of words from a terminal using scanf function.

The program shown in Fig. 8.1 reads four words and displays them on the screen. Note that the string 'Oxford Road' is treated as two words while the string 'Oxford-Road' as one word.

Program
```c
main( )
{
    char word1[40], word2[40], word3[40], word4[40];
    printf("Enter text : \n");
    scanf("%s %s", word1, word2);
    scanf("%s", word3);
    scanf("%s", word4);
    printf("\n");
    printf("word1 = %s\nword2 = %s\n", word1, word2);
    printf("word3 = %s\nword4 = %s\n", word3, word4);
}
```

### Output

```
Enter text :
Oxford Road, London M17ED
word1 = Oxford
word2 = Road,
word3 = London
word4 = M17ED
Enter text :
Oxford-Road, London-M17ED United Kingdom
word1 = Oxford-Road
word2 = London-M17ED
word3 = United
word4 = Kingdom
```

### Fig. 8.1 Reading a series of words using scanf function

We can also specify the field width using the form %ws in the scanf statement for reading a specified number of characters from the input string. Example:

```c
scanf("%ws", name);
```

- The width w is equal to or greater than the number of characters typed in. The entire string will be stored in the string variable.
- The width w is less than the number of characters in the string. The excess characters will be truncated and left unread.

Consider the following statements:

```c
char name[10];
scanf("%5s", name);
```

The input string RAM will be stored as:

![](img/acff8e5ea467309778ced9af87769659_122_1.png)

The input string KRISHNA will be stored as:

![](img/acff8e5ea467309778ced9af87769659_122_2.png)

## Reading a Line of Text

We have seen just now that scanf with %s or %ws can read only strings without whitespaces. That is, they cannot be used for reading a text containing more than one word. However, C supports a format specification known as the edit set conversion code %[. ] that can be used to read a line containing a variety of characters, including whitespaces. Recall that we have used this conversion code in Chapter 4. For example, the program segment

```c
char line[80];
scanf("%[^\n]", line);
printf("%s", line);
```

will read a line of input from the keyboard and display the same on the screen. We would very rarely use this method, as C supports an intrinsic string function to do this job. This is discussed in the next section.

## Using getchar and gets Functions

We have discussed in Chapter 4 as to how to read a single character from the terminal, using the function **getchar**. We can use this function repeatedly to read successive single characters from the input and place them into a character array. Thus, an entire line of text can be read and stored in an array. The reading is terminated when the newline character ('\n') is entered and the null character is then inserted at the end of the string. **The getchar** function call takes the form:

```c
char ch;
ch = getchar( );
```

Note that the **getchar** function has no parameters.

### Example 8.2 Write a program to read a line of text containing a series of words from the terminal.

The program shown in Fig. 8.2 can read a line of text (up to a maximum of 80 characters) into the string **line** using **getchar** function. Every time a character is read, it is assigned to its location in the string **line** and then tested for **newline** character. When the **newline** character is read (signalling the end of line), the reading loop is terminated and the **newline** character is replaced by the null character to indicate the end of character string.

When the loop is exited, the value of the index c is one number higher than the last character position in the string since it has been incremented after assigning the new character to the string. Therefore the index value c-1 gives the position where the **null** character is to be stored.

Program
```c
#include <stdio.h>
main( )
{
char line[81], character;
int c;
c = 0;
printf("Enter text. Press <Return> at end\n");
do
{
character = getchar();
line[c] = character;
c++;
}
while(character != '\n');
c = c - 1;
line[c] = '\0';
printf("\n%s\n", line);
}
```

### Output

```
Enter text. Press <Return> at end
Programming in C is interesting.
Programming in C is interesting.
Enter text. Press <Return> at end
National Centre for Expert Systems, Hyderabad.
National Centre for Expert Systems, Hyderabad.
```

### Fig. 8.2 Program to read a line of text from terminal

Another and more convenient method of reading a string of text containing whitespaces is to use the library function **gets** available in the <stdio.h> header file. This is a simple function with one string parameter and called as under:

```c
gets(str);
```

**str** is a string variable declared properly. It reads characters into **str** from the keyboard until a new-line character is encountered and then appends a null character to the string. Unlike **scanf**, it does not skip whitespaces. For example the code segment

```c
char line[80];
gets(line);
printf("%s", line);
```

reads a line of text from the keyboard and displays it on the screen. The last two statements may be combined as follows:

```c
printf("%s", gets(line));
```

(Be careful not to input more character than can be stored in the string variable used. Since C does not check array-bounds, it may cause problems.)

C does not provide operators that work on strings directly. For instance we cannot assign one string to another directly. For example, the assignment statements.

```c
string = "ABC";
string1 = string2;
```

are not valid. If we really want to copy the characters in **string2** into **string1**, we may do so on a character-by-character basis.

### Example 8.3 Write a program to copy one string into another and count the number of characters copied.

The program is shown in Fig. 8.3. We use a for loop to copy the characters contained inside **string2** into the **string1**. The loop is terminated when the **null** character is reached. Note that we are again assigning a null character to the **string1**.

Program
```c
main( )
{
 char string1[80], string2[80];
 int i;
 printf("Enter a string \n");
 printf("?\n");
 scanf("%s", string2);
 for( i = 0 ; string2[i] != '\0'; i++)
 string1[i] = string2[i];
 string1[i] = '\0';
 printf("\n");
 printf("%s\n", string1);
 printf("Number of Characters = %d\n", i );
}
```

### Output

```
Enter a string
?Manchester
Manchester
Number of characters = 10
Enter a string
?Westminster
Westminster
Number of characters = 11
```

### Fig. 8.3 Copying one string into another

## 8.4 WRITING STRINGS TO SCREEN

### Using printf Function

We have used extensively the printf function with %s format to print strings to the screen. The format %s can be used to display an array of characters that is terminated by the null character. For example, the statement

```c
printf("%s", name);
```

can be used to display the entire contents of the array name. We can also specify the precision with which the array is displayed. For instance, the specification

%10.4 indicates that the first four characters are to be printed in a field width of 10 columns

However, if we include the minus sign in the specification (e.g., %-10.4s), the string will be printed left-justified. The Example 8.4 illustrates the effect of various %s specifications.

### Example 8.4 Write a program to store the string "United Kingdom" in the array country and display the string under various format specifications.

The program and its output are shown in Fig. 8.4. The output illustrates the following features of the %s specifications.

- When the field width is less than the length of the string, the entire string is printed.
- The integer value on the right side of the decimal point specifies the number of characters to be printed.
- When the number of characters to be printed is specified as zero, nothing is printed.
- The minus sign in the specification causes the string to be printed left-justified.
- The specification % .ns prints the first n characters of the string.

Program
```c
main( )
{
 char country[15] = "United Kingdom";
 printf(" \n");
 printf("*123456789012345*\n");
 printf("---------------\n");
 printf("%15s\n", country);
 printf("%-15s\n", country);
 printf("%4.5s\n", country);
 printf("%-4.5s\n", country);
 printf("%4.15s\n", country);
 printf("%-4.15s\n", country);
 printf("%s\n", country);
 printf("%-s\n", country);
 printf("---------------\n");
}
```

### Output

```
*123456789012345*
---------------
United Kingdom
United Kingdom
United
United
Uni
United Kingdom
---------------
```

### Fig. 8.4 Writing strings using %s format
