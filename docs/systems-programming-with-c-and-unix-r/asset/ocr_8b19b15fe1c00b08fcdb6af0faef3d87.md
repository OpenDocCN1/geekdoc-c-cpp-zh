of the array as selected by the user. The program should require two arguments, one being the filename and the second being the number of the desired entry. The program should not read the entire file; it should use other methods to access only the desired entry. The retreived information should be displayed, and then the program should exit.

12. Write a program that will display text on any terminal. The program should prompt the user for the name of the device file for the terminal on which to display output, as well the output to display. It should then perform the necessary I/O operations. This process should repeat until the user decides to exit the program.

13. Write a program that allows the user to search an ASCII text file loaded into main memory. The program should be able to search by byte value, ASCII string, or address (memory, not file). The program should report the answer, surrounded by context, that is, part of the file on either side of the answer. The program should run until the user selects an option to quit.

The program must use a command line argument to discover the name of the file to load. The program must use dynamic memory allocation to create an array (remember, arrays are pointers) of bytes in which to load and process the file. The array should allow addressing of individual bytes from the file, and it should be exactly the same size (in bytes) as the file.

Once loaded, the program should go into a loop, providing the user with four options. The first option allows the user to specify a byte value (0–255). Given a value, the program displays all occurrences in the array of that value. The display should take the form of:

```
address context value context
```

where address is the base 10 address of the location in memory (not the array index, and not the file address). The value and context should be displayed using ASCII symbols. Context should be the 5 bytes immediately preceding the value, and the 5 bytes immediately following the value. Do not be concerned if the ASCII symbols for the context or value are nonprintable characters; simply print them. However, printing of symbols should not go beyond the beginning of the array, or past the end of the array. If the context reaches past these boundaries, an appropriate message should be displayed prior to the context, or after the context, as the case warrants.

The second program option allows the user to specify an ASCII string. Given that string, the program displays all occurrences in the array of that string. The display should look exactly as it did for option 1 (with the string in place of the