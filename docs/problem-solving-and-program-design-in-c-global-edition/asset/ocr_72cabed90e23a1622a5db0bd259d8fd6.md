printed on the next line before another newline character is printed, a blank line will appear in the output. For example, the calls

```
printf("Here is the first line.\n");
printf("\nand this is the second.\n");
```

produce two lines of text with a blank line in between:

Here is the first line.
and this is the second.

The blank line appears because the newline character terminates the first format string and begins the second. Notice that because the format strings of these calls to printf contain no placeholders, no print list of variables is needed.

If a printf format string contains \n in the middle of the string

```
printf("This sentence appears \n on two lines.\n");
```

the characters after the \n appear on a new output line:

This sentence appears
on two lines.

In the next section, we will see examples where the newline escape sequence is omitted.

prompt (prompting message) a message displayed to indicate what data to enter and in what form

**Displaying Prompts** When input data are needed in an interactive program, you should use the printf function to display a prompting message, or prompt, that tells the program user what data to enter. The printf statement below

```
printf("Enter the distance in miles> ");
scanf("%lf", &miles);
```

displays a prompt for square meters (a numeric value). The printf statement displays the format string and advances the cursor to the screen position following this string. The program user can then type in the data value requested, which is processed by the scanf function as described next. The cursor is advanced to the next line when the user presses the <return> or <enter> key.

# The scanf Function

The statement

```
scanf("%lf", &miles);
```

calls function scanf (pronounced "scan-eff") to copy data into the variable miles. Where does function scanf get the data it stores in the variable miles? It copies the data from the standard input device. In most cases, the standard input device is the keyboard; consequently, the computer will attempt to store in miles whatever data the program user types at the keyboard.