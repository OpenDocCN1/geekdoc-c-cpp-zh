You can write more than one statement on a line. For example, the line printf("Enter distance in miles "); scanf("%lf", &miles); contains a statement that displays a prompt and a statement that gets the data requested. We recommend that you place only one statement on a line because it improves readability and makes it easier to maintain a program.

# Program Style Spaces in Programs

The consistent and careful use of blank spaces can improve the style of a program. A blank space is required between consecutive words in a program line. The compiler ignores extra blanks between words and symbols, but you may insert space to improve the readability and style of a program. You should always leave a blank space after a comma and before and after operators such as *, -, and =. You should indent the body of the main function and insert blank lines between sections of the program.

Although stylistic issues have no effect whatever on the meaning of the program as far as the computer is concerned, they can make it easier for people to read and understand the program. Take care, however, not to insert blank spaces where they do not belong. For example, there cannot be a space between the characters that surround a comment (/* and */). Also, you cannot write the identifier MAX_ITEMS as MAX ITEMS.

# Comments in Programs

Programmers can make a program easier to understand by using comments to describe the purpose of the program, the use of identifiers, and the purpose of each program step. Comments are part of the program documentation because they help others read and understand the program. The compiler, however, ignores comments and they are not translated into machine language.

A comment can appear by itself on a program line, at the end of a line following a statement, or embedded in a statement. In the following variable declarations, the first comment is embedded in the declaration, while the second one follows the declaration.

```
double miles, /* input - distance in miles */
kms; /* output - distance in kilometers */
```

We document most variables in this way.

# Program Style Using Comments

Each program should begin with a header section that consists of a series of comments specifying

+   - the programmer's name
+   - the date of the current version
+   - a brief description of what the program does

program documentation information (comments) that enhances the readability of a program