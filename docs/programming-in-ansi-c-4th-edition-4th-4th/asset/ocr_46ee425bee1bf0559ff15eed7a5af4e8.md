The address array is created in memory as shown below:

![](bbox=[0.13, 0.09, 0.35, 0.14])

Note that the unused locations are filled with garbage.

If we want to read the entire line 'NEW YORK', then we may use two character arrays of appropriate sizes. That is,

```
```c
char adr1[5], adr2[5];
scanf("%s %s", adr1, adr2);
```
```

with the line of text

NEW YORK

will assign the string 'NEW' to adr1 and 'YORK' to adr2.

# Example 8.1 Write a program to read a series of words from a terminal using scanf function.

The program shown in Fig. 8.1 reads four words and displays them on the screen. Note that the string 'Oxford Road' is treated as two words while the string 'Oxford-Road' as one word.

```
```c
Program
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
```

# Output

```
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
```
```

```
```
word2 = London-M17ED
word3 = United
word4 = Kingdom
```
```

# Fig. 8.1 Reading a series of words using scanf function

We can also specify the field width using the form %ws in the scanf statement for reading a specified number of characters from the input string. Example:

```
```c
scanf("%ws", name);
```
```

+   1. The width w is equal to or greater than the number of characters typed in. The entire string will be stored in the string variable.
+   2. The width w is less than the number of characters in the string. The excess characters will be truncated and left unread.

Consider the following statements:

```
```c
char name[10];
scanf("%5s", name);
```
```

The input string RAM will be stored as:

![](bbox=[0.6, 0.46, 0.8, 0.5])

The input string KRISHNA will be stored as:

![](bbox=[0.6, 0.54, 0.8, 0.59])

# Reading a Line of Text

We have seen just now that scanf with %s or %ws can read only strings without whitespaces. That is, they cannot be used for reading a text containing more than one word. However, C supports a format specification known as the edit set conversion code %[. ] that can be used to read a line containing a variety of characters, including whitespaces. Recall that we have used this conversion code in Chapter 4. For example, the program segment

```
```c
char line [80];
scanf("%[^\n]", line);
printf("%s", line);
```
```

will read a line of input from the keyboard and display the same on the screen. We would very rarely use this method, as C supports an intrinsic string function to do this job. This is discussed in the next section.