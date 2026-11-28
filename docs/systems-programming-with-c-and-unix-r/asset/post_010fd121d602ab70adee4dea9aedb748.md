
```
apple->x = testd;
fpt = fopen("out3", "r");
fread(&tv[1], sizeof(struct frog), 1, fpt);
fclose(fpt);
(*turtle).x = 7.3;
(*apple).y = 3.6;
turtle.y = 1.5;
*(&tv[1].x) = 6.4;
printf("%lf\n", tv[1].y);
}
```

- 4. Describe two ways in which shell pipelining can be useful during program development.

- 5. Consider the code given below. Write a custom print function “cprintf()” that implements a buffer. The function takes a single string as input and returns nothing. All bytes in the string are buffered until the percent symbol (%) is encountered. Upon encountering that symbol, all contents of the buffer should be flushed (printed to the stdout stream) and the buffer should be reset to empty. The percent symbol should not be printed; it is only a trigger. The buffer only needs to be large enough for this example, do not worry about overflow. The newline character should be printed but should not cause a flush.

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* custom function cprintf() goes here */

main()
{
cprintf("Test\n");
sleep(1);
cprintf("%ke%st\n");
sleep(1);
cprintf("All done\n");
}
```

If your function works correctly, in what chronological manner should the printed text appear? (Hint: in order to implement this function, the contents of the buffer must persist through multiple calls to the function.)

- 6. Using the same instructions as given in Exercise 5, there is a potential problem with flushing the buffer. If the last byte that the cprintf() function received before the program ends is the percent symbol, then it will work fine. However, if the program ends with bytes still in the buffer, they will be lost and never appear on the stdout stream.

Discuss a way in which this could be fixed so that the buffer would also flush whenever the program ended. Your solution can take one of several approaches. Think conceptually even if you are not sure how to code your approach.

- 7. Consider the variable declaration below. Write code that opens a file for output and uses a single line of code to write out all of the declared variable(s).

```
struct inventory {
   char name[30];
   int count;
   float price;
} log[75];
```

- 8. Write a program that reads a text file and reports the total count of words of each length. A word is defined as any contiguous set of alphanumeric characters, including symbols. For example, in the current sentence there are 10 words. The filename should be given at the command line as an argument. The file should be read one word at a time. A count should be kept for how many words have a given length. For example, the word “frog” is 4 bytes in length; the word “turtle” is 6 bytes in length. The program should report the total word counts of all lengths between 3 and 15 bytes. Words with lengths outside that range should not be counted.

- 9. Write a program that reads a text file and prints out any words that begin with a user-given string. The filename should be given at the command line as an argument. The program should prompt the user for the search string. The program should then read the file one word at a time and print out the word if its first N bytes match the search string, where N is the length of the search string.

- 10. The program listed in Section 5.3.2 did not correctly remove all the desired punctuation marks in the given test file. Debug the program and correct it. Make another test file and expected output file to use during debugging.

- 11. Consider the following structure template and variable definition:

```
struct rec {
   char name[30];
   double ppg;
   int years;
} team[12];
```

Suppose there is a file in which the entire variable team has been written in its natural array order. Write a program that accesses the file and reads a single entry of the array as selected by the user. The program should require two arguments, one being the filename and the second being the number of the desired entry. The program should not read the entire file; it should use other methods to access only the desired entry. The retrieved information should be displayed, and then the program should exit.

- 12. Write a program that will display text on any terminal. The program should prompt the user for the name of the device file for the terminal on which to display output, as well the output to display. It should then perform the necessary I/O operations. This process should repeat until the user decides to exit the program.

- 13. Write a program that allows the user to search an ASCII text file loaded into main memory. The program should be able to search by byte value, ASCII string, or address (memory, not file). The program should report the answer, surrounded by context, that is, part of the file on either side of the answer. The program should run until the user selects an option to quit.

The program must use a command line argument to discover the name of the file to load. The program must use dynamic memory allocation to create an array (remember, arrays are pointers) of bytes in which to load and process the file. The array should allow addressing of individual bytes from the file, and it should be exactly the same size (in bytes) as the file.

Once loaded, the program should go into a loop, providing the user with four options. The first option allows the user to specify a byte value (0–255). Given a value, the program displays all occurrences in the array of that value. The display should take the form of:

```
address context value context
```

where address is the base 10 address of the location in memory (not the array index, and not the file address). The value and context should be displayed using ASCII symbols. Context should be the 5 bytes immediately preceding the value, and the 5 bytes immediately following the value. Do not be concerned if the ASCII symbols for the context or value are nonprintable characters; simply print them. However, printing of symbols should not go beyond the beginning of the array, or past the end of the array. If the context reaches past these boundaries, an appropriate message should be displayed prior to the context, or after the context, as the case warrants.

The second program option allows the user to specify an ASCII string. Given that string, the program displays all occurrences in the array of that string. The display should look exactly as it did for option 1 (with the string in place of the value). The third program option allows the user to specify an address (memory), and displays that address as for option 1. The fourth program option allows the user to quit. Appropriate error checking must take place for bounds on expected input (for example, a value must be 0–255, and an address must be within the expected range).

- 14. Write two programs that encode and decode plain text files. The encryption is a simple cipher, replacing each alphanumeric symbol with a shifted value. Here are two examples:

```
Dog3 => shifted +1 => Eph4
Cat .. 0 => shifted -1 => Bzs .. 9
```

Only letter (upper- and lowercase) and numeric (0–9) symbols should be affected. All other symbols should pass through encryption and decryption unaffected. The shifting of a symbol should wrap around its set. For example, the symbol "a" shifted -1 should become "z." The symbol "9" shifted +1 should become "0." The symbol "Z" shifted +2 should become "B." This is also demonstrated in the examples above.

The first program should encode text. It should prompt for one word (string) at a time, encode it, and print out the encoded version. This should continue until the single symbol "" is given as input, which should terminate the program. The first program must accept a single command line argument defining the shift delta. The value of delta must be an integer between -9 and +9, inclusive.

The second program should decode encrypted text. It should be unaware of the value of delta used to encode the text. Instead, it must figure out the value of delta by trying to decrypt using all possible values for delta and examining the resulting text. To examine the result, the program must use the dictionary stored in the linux.words file (usually found in /usr/share/dict, depending on your system's installation of ispell). It should compare every potential decrypted word with the dictionary, looking for a match. Whichever value for delta produces the most matches with words in the dictionary should be assumed to be the correct value for delta. The program should print out the decrypted text using that value of delta (and it should not print out anything else).

Assume that the message being encrypted or decrypted consists of fewer than 100 words, and that no word is longer than 30 characters.

Develop the programs using shell I/O redirection techniques, including taking stdin from a file, piping stdout from the encoder to stdin on the decoder, and placing stdout to a file. These operations should work.
