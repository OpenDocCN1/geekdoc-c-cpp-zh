It causes the computer to display the message “How many hours did you work?” on the screen. Statements can be a combination of key words, operators, and programmer-defined symbols. Statements usually occupy only one line in a program, but sometimes they are spread out over more than one line.

# Variables

A variable is a named storage location in the computer’s memory for holding a piece of data. The data stored in variables may change while the program is running (hence the name “variable”). Notice that in Program 1-1 the words hours, rate, and pay appear in several places. All three of these are the names of variables. The hours variable is used to store the number of hours the user worked. The rate variable stores the user’s hourly pay rate. The pay variable holds the result of hours multiplied by rate, which is the user’s gross pay.

NOTE: Notice the variables in Program 1-1 have names that reflect their purpose. This is considered good programming because it makes it easy to guess what each variable is being used for just by reading its name. This is discussed further in Chapter 2.

Variables are symbolic names that represent locations in the computer’s random-access memory (RAM). When information is stored in a variable, it is actually stored in RAM. Assume a program has a variable named length. Figure 1-8 illustrates the way the variable name represents a memory location.

# Figure 1-8

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 |

In Figure 1-8 the variable length is holding the value 72. The number 72 is actually stored in RAM at address 23, but the name length symbolically represents this storage location. You can think of a variable as a box that holds information. In Figure 1-8, the number 72 is stored in the box named length. Only one item may be stored in the box at any given time. If the program stores another value in this box, it will take the place of the number 72.

# Variable Definitions

In programming, there are two general types of data: numbers, such as 3, and characters, such as the letter ‘A’. Numbers are used to perform mathematical operations, and characters are used to print information on the screen or on paper.