Here is the output, with user input highlighted:

```
Enter the title for this execution.
Demonstrating Interactive Input/Output
Enter the part number:
23
Enter the quantity of this part ordered:
6
Enter the unit price for this part:
33.4
Demonstrating Interactive Input/Output
Part 23, quantity 6, at $ 33.40 each
totals $ 200.40
```

Go back and look at the program in the previous section. It is the same program with no prompts and no formatting. If you were the person entering the information, which program would you prefer to use? If your job required you to read the output, which version would you find more usable?

The amount of information you should put into your prompts depends on who will use the program. If you are writing a program for people who are not familiar with computers, your messages should be more detailed. For example, the prompt might read, "Type a four-digit part number, then press the key marked Enter." If the program will be used frequently by the same people, you might shorten the prompts: "Enter PN" and "Enter Qty." If the program is intended for very experienced users, you can prompt for several values at once and have them type all of the values on one input line:

```
Enter PN, Qty, Unit Price:
```

In programs that use large amounts of data, this method saves the user keystrokes and time. Of course, it also makes it easier for the user to enter values in the wrong order. In such situations, echo printing the data is especially important.

The decision about whether a program should echo print its input or not also depends on how experienced the users are and on which task the program is to perform. If the users are experienced and the prompts are clear, as in the first example, then echo printing is probably not required. If the users are novices or multiple values can be input at once, echo printing should be used. If the program takes a large quantity of data as input and the users are experienced, rather than echo print the data, the data may be stored in a separate file that can be checked after all of the data is input. We discuss how to store data into a file later in this chapter.

Prompts are not the only way in which programs interact with users. It can be helpful to have a program print out some general instructions at the beginning ("Press Enter after typing each data value. Enter a negative number when done."). When data are not entered in the correct form, a message that indicates the problem should be printed. For users who