

```c
dummy[] = "\0";
strcat(name[j], dummy);
strcat(name[j], " ");
dummy[0] = second_name[0][0];
dummy[1] = "\0";
strcat(name[j], dummy);
}
/* Alphabetical ordering of surnames */
for(i=1; i < CUSTOMERS-1; i++)
{ for(j=i; j < CUSTOMERS-i; j++)
if(strcmp(name[j-1], name[j]) > 0)
{ /* Swapping names */
strcpy(dummy, name[j-1]);
strcpy(name[j-1], name[j]);
strcpy(name[j], dummy);
/* Swapping telephone numbers */
strcpy(dummy, telephone[j-1]);
strcpy(telephone[j-1], telephone[j]);
strcpy(telephone[j], dummy);
}
/* printing alphabetical list */
printf("\nCUSTOMERS LIST IN ALPHABETICAL ORDER \n\n");
for(i=0; i < CUSTOMERS ; i++)
printf("%-20s %-10s\n", name[i], telephone[i]);
}
```

### Output

```
Input names and telephone numbers
Gottfried Wilhelm Leibnitz 711518
Joseph Louis Lagrange 869245
Jean Robert Argand 900823
Carl Friedrich Gauss 806788
Simon Denis Poisson 852240
Friedrich Wilhelm Bessel 719731
Charles Francis Sturm 222031
George Gabriel Stokes 545454
Mohandas Karamchand Gandhi 362718
Josiah Willard Gibbs 823145
```

```
CUSTOMERS LIST IN ALPHABETICAL ORDER

Argand, J.R 900823
Bessel, F.W 719731
Gandhi, M.K 362718
Gauss, C.F 806788
Gibbs, J.W 823145
Lagrange, J.L 869245
Leibnitz, G.W 711518
Poisson, S.D 852240
Stokes, G.G 545454
Sturm, C.F 222031
```

### Fig. 8.12 Program to alphabetize a customer list

## Review Questions

- 8.1 State whether the following statements are true or false
  - (a) When initializing a string variable during its declaration, we must include the null character as part of the string constant, like "GOOD\0".
  - (b) The gets function automatically appends the null character at the end of the string read from the keyboard.
  - (c) When reading a string with scanf, it automatically inserts the terminating null character.
  - (d) String variables cannot be used with the assignment operator.
  - (e) We cannot perform arithmetic operations on character variables.
  - (f) We can assign a character constant or a character variable to an int type variable.
  - (g) The function scanf cannot be used in any way to read a line of text with the white-spaces.
  - (h) The ASCII character set consists of 128 distinct characters.
  - (i) In the ASCII collating sequence, the uppercase letters precede lowercase letters.
  - (j) In C, it is illegal to mix character data with numeric data in arithmetic operations.
  - (k) The function getchar skips white-space during input.
  - (l) In C, strings cannot be initialized at run time.
  - (m) The input function gets has one string parameter.
  - (n) The function call strcpy(s2, s1); copies string s1 into string s2.
  - (o) The function call strcmp("abc", "ABC"); returns a positive number.

- 8.2 Fill in the blanks in the following statements.
  - (a) We can use the function specification ______ in scanf to read a line of text.
  - (b) We can initialize a string using the string manipulation function ______.
  - (c) The function strncat has ______ parameters.
  - (d) To use the function atoi in a program, we must include the header file ______.
  - (e) The function ______ does not require any conversion specification to read a string from the keyboard.
  - (f) The function _______ is used to determine the length of a string.
  - (g) The _______ string manipulation function determines if a character is contained in a string.
  - (h) The function _______ is used to sort the strings in alphabetical order.
  - (i) The function call **strcat (s2, s1);** appends _______ to _______.
  - (j) The **printf** may be replaced by _______ function for printing strings.

- 8.3 Describe the limitations of using **getchar** and **scanf** functions for reading strings.

- 8.4 Character strings in C are automatically terminated by the **null** character. Explain how this feature helps in string manipulations.

- 8.5 Strings can be assigned values as follows:
  - (a) During type declaration `char string[] = "........";`
  - (b) Using `strcpy` function `strcpy(string, "........");`
  - (c) Using `scanf` function `scanf("%s", string);`
  - (d) Reading using `gets` function `gets(string);`
  - (e) Reading character by character

- 8.6 Assuming the variable **string** contains the value "The sky is the limit", determine what output will the following program segments will be.
  - (a) `printf("%s", string);`
  - (b) `printf("%25.10s", string);`
  - (c) `printf("%-25s", string);`
  - (d) `for(i=0; string[i] != '\0'; i++) printf("%c", string[i]);`
  - (e) `for(i=0; string[i] != '\0'; i++) printf("%d\n", string[i]);`
  - (f) `for(i=0; i <= strlen(string); ) { string[i++] = i; printf("%+4 = %c", string[i]); }`
  - (g) `printf("%c\n", string[10] + 5); printf("%c\n", string[10] + 5)`

- 8.7 Which of the following statements will correctly store the concatenation of strings s1 and s2 in string s3?
  - (a) `s3 = strcat(s1, s2);`
  - (b) `strcat(s1, s2, s3);`
  - (c) `strcat(s3, s2, s1);`
  - (d) `strcpy(s3, strcat(s1, s2));`
  - (e) `strcat(s3, strcat(s1, s2));`
  - (f) `strcpy(strcat(s1, s2), s3);`

- 8.8 What will be the output of the following statement? `printf("%d", strcmp("push", "pull"));`

- 8.9 Assume that s1, s2 and s3 are declared as follows:
  `char s1[10] = "he", s2[20] = "she", s3[30], s4[30];`
  What will be the output of the following statements executed in sequence?

  ```
  printf("%s", strcpy(s3, s1));
  printf("%s", strcat(strcat(strcpy(s4, s1), "or*"), s2));
  printf("%d %d", strlen(s2)+strlen(s3), strlen(s4));
  if("ad" > "bd")
  ```

- 8.10 Find errors, if any, in the following code segments;
  - (a) `char str[10]; strncpy(str, "GOOD", 3); printf("%s", str);`
  - (b) `char str[10]; strcpy(str, "Balagurusamy"); if(strstr("Balagurusamy", "guru") == 0); printf("Substring is found");`
  - (c) `char s1[5], s2[10]; gets(s1, s2);`
  - (d) `gets(s1, s2);`

- 8.11 What will be the output of the following segment?
  `char s1[] = "Kolkata"; char s2[] = "Pune"; strcpy(s1, s2); printf("%s", s1);`

- 8.12 What will be the output of the following segment?
  `char s1[] = "NEW DELHI"; char s2[] = "BANGALORE"; strcpy(s1, s2, 3); printf("%s", s1);`

- 8.13 What will be the output of the following code?
  `char s1[] = "Jaipur"; char s2[] = "Jaipur"; if(strcmp(s1, s2, 2)); printf("stringcmp(s1, s2, 2");`

- 8.14 What will be the output of the following code?
  `char s1[] = "ANIL KUMAR GUPTA"; char s2[] = "KUMAR"; printf(strstr(s1, s2));`

- 8.15 Compare the working of the following functions:
  - (a) `strcpy` and `strncpy;`
  - (b) `strcmp` and `strcmpi;` and
  - (c) `strcmp` and `strcmp;`

## Programming Exercises

- 8.1 Write a program, which reads your name from the keyboard and outputs a list of ASCII codes, which represent your name.

- 8.2 Write a program to do the following:
  - (a) To output the question "Who is the inventor of C ?"
  - (b) To accept an answer.
  - (c) To print out "Good" and then stop, if the answer is correct.
  - (d) To output the message 'try again', if the answer is wrong.
  - (e) To display the correct answer when the answer is wrong even at the third attempt and stop.

- 8.3 Write a program to extract a portion of a character string and print the extracted string. Assume that m characters are extracted, starting with the nth character.

- 8.4 Write a program which will read a text and count all occurrences of a particular word.

- 8.5 Write a program which will read a string and rewrite it in the alphabetic order. For example, the word STRING should be written as GINRST.

- 8.6 Write a program to replace a particular word by another word in a given string. For example, replace 'PASCAL' language should be replaced by 'C' in the text 'It is good to program in PASCAL language'.

- 8.7 A Maruti car dealer maintains a record of sales of various vehicles in the following form:

| Vehicle type | Month of sales | Price |
| --- | --- | --- |
| MARUTI-800 | 02/01 | 210000 |
| MARUTI-DX | 07/01 | 265000 |
| GYPSY | 04/02 | 315750 |
| MARUTI-VAN | 08/02 | 240000 |

Write a program to read this data into a table of strings and output the details of particular vehicle sold during a specified period. The program should request the user to input the vehicle type and the period (starting month, ending month).

- 8.8 Write a program that reads a string from the keyboard and determines whether it is a palindrome or not. (A string is a palindrome if it can be read from left and right with the same meaning. For example, Madam and Anna are palindrome strings. Ignore capitalization.)

- 8.9 Write a program that reads the cost of an item in the form RRRR.PP (Where RRRR represents the rupees and PP denotes Paise) and converts the value to a string of words that expresses the numeric value in words. For example, if we input 125.75, the output should be 'ONE HUNDRED TWENTY FIVE AND PAISE SEVENTY FIVE'.

- 8.10 Develop a program that will read and store the details of a list of students in format

| Roll No. | Name | Marks obtained |
| --- | --- | --- |

and produce the following output lists:
  - (a) Alphabetical list of names, roll numbers and marks obtained.
  - (b) List sorted on roll number.
  - (c) List sorted on marks (rank-wise list)

- 8.11 Write a program to read two strings and compare them using the function strcmp

- 8.12 Write a program that reads a line of text from the keyboard and print out the number of occurrences of a given substring using the function strstr().

- 8.13 Write a program that will copy m consecutive characters from a string s1 beginning position n into another string s2.

- 8.14 Write a program to create a directory of students with roll numbers. The program should display the roll number for a specified name and vice-versa.

- 8.15 Given a string
  `char str [ ] = "123456789";`

  Write a program that displays the following:

  ```
  1
  2 3 2
  3 4 5 4 3
  4 5 6 7 6 5 4
  5 6 7 8 9 8 7 6 5
  ```

