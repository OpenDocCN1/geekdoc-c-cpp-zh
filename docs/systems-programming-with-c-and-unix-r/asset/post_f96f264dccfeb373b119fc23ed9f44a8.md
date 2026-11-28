
other languages. This leads to a lack of understanding how scripting languages fit into the big picture of computing.

Scripting languages are only one of many tools available for programming work. When used efficiently, they can save programming time. However, a programmer should use a scripting language only if it has features that specifically support the type of work for which the programmer is tasked. Forcing a scripting language upon a problem can not only result in longer programming time, but it can also yield inefficient code that runs more slowly than necessary, and code that is difficult to administer because of the lack of formal methods in most scripting languages. For example, it would not be prudent to write a codec (data compressor and decompressor) using a scripting language.

New scripting languages are invented periodically. They typically arise as a group of programmers find themselves doing a specific type of repetitive work. Seeking time savings, the group develops a scripting language to simplify or automate parts of the work. It is highly likely that a computing professional will see several scripting languages throughout his or her career. Understanding their design goals and limitations helps one make good decisions about how to use scripting languages for programming work.

## Questions and Exercises

- 1. What is the primary goal in using a scripting language for programming work?
- 2. What two things are commonly done to a script file in order to treat it as a program?
- 3. What shortcuts do scripting languages provide with respect to variables?
- 4. Write a shell program that renames all files in the current directory. It should remove all vowels from the filenames. For example, `apple1.txt` should be renamed `ppl1.txt`. If the resulting filename is an empty string, then the file should not be renamed.
- 5. Write a shell program that counts the number of files in a given directory. The directory should be specified as a command line argument. The program does not need to count files recursively in subdirectories; instead, it should not count subdirectories at all.
- 6. Write a shell program that parses a given file and counts all occurrences of words that contain one or more “e” letters. For example, the count of words containing one or more e’s in this sentence is 6. Write the same program using the C language. Compare how long it takes to write each program, and the length of the program code.
- 7. Write a Perl program that parses the source for a web page and outputs a list of any email addresses contained in the source. The program should use pattern matching to determine what is an email address, according to the form name@place.place, where place must be an alphanumeric string. For testing, most web browsers have an option to view and save the source of a web page.
- 8. Write a Perl program that backs up a directory of files. It should perform the backup by copying each file from the given directory to a backup directory. The program should take two command line arguments, one being the path of the directory to copy, the second being the name of the path in which to place the backup. If the backup is performed repeatedly, the program should recopy only those files that have been modified since the last time they were backed up. The program should ignore subdirectories; it needs to backup files only within the given directory.
- 9. Write a Perl program that automates the creation of a personal web page. The program should take as a command line argument the name of a file containing the following data in text format:

- name
- address
- email

- biographical sketch

- web link #1
- web link #2
- .

The program should create a web page file according to the following format:

```
<TITLE>name's Web Page</TITLE>
name<P>
address<P>
email<P>
<HR>
<H2>Biography</H2>
biographical sketch<P>
<HR>
<H2>Favorite web links</H2>
<UL>
<LI> <A HREF="http://...web link #1...">
name of link #1</A></P>
<LI> <A HREF="http://...web link #1...">
name of link #2</A></P>
... repeat for all web links
</UL>
```

The web page should be tested using any web browser to display it.

- 10. Write a Perl program that parses a text file and removes all occurrences of the following eight punctuation marks: " . ; : , ! ? . Write the same program using the C language. Compare how long it takes to write each program, and the length of the program code.

- 11. How do shell scripting and MATLAB differ in how data is stored and treated?

- 12. Write a MATLAB program that determines if one circle is entirely inside a second circle. The program should prompt the user for the center point and radius of two circles, and then perform the computation. The program should print out a text message declaring the answer, and plot the two circles for display.

- 13. Write a MATLAB program that reads a text file and displays a histogram of the occurrences of the 26 letters of the English alphabet. For example, the count of a's in this sentence is 2. That count should be computed for every letter. Counts should be case insensitive, and all other characters should be ignored. The counts should be displayed as a plot, with appropriately labeled axes and a title.

- 14. Write a MATLAB program to solve triangles. Follow the instructions in Exercise 7 in Chapter 8. After solving for a triangle, the program should display the triangle in a plot.

## ASCII Table

The following tables provide the binary, decimal, and symbol codes or glyphs for the American Standard Code for Information Interchange (ASCII) bit model. The decimal values 0–31 and 127 are control characters and do not have visual glyphs; the others represent printable characters. For the nonprintable characters, a description is provided as well as a character escape code (not all nonprintable characters have escape codes) that can be used in C programming and other related languages such as Perl.

## Control characters

| Decimal | Symbol | Binary | Escape code | Description |
|---|---|---|---|---|
| 0 | NUL | 00000000 | \0 | null character |
| 1 | SOH | 00000001 | | start of header |
| 2 | STX | 00000010 | | start of text |
| 3 | ETX | 00000011 | | end of text |
| 4 | EOT | 00000100 | | end of transmission |
| 5 | ENQ | 00000101 | | enquiry |
| 6 | ACK | 00000110 | | acknowledgment |
| 7 | BEL | 00000111 | \a | bell |
| 8 | BS | 00001000 | \b | backspace |
| 9 | HT | 00001001 | \t | horizontal tab |
| 10 | LF | 00001010 | \n | line feed |
| 11 | VT | 00001011 | \v | vertical tab |
| 12 | FF | 00001100 | \f | form feed |
| 13 | CR | 00001101 | \r | carriage return |
| 14 | SO | 00001110 | | shift out |
| 15 | SI | 00001111 | | shift in |
| 16 | DLE | 00010000 | | data link escape |
| 17 | DC1 | 00010001 | | device control 1 |
| 18 | DC2 | 00010010 | | device control 2 |
| 19 | DC3 | 00010011 | | device control 3 |
| 20 | DC4 | 00010100 | | device control 4 |
| 21 | NAK | 00010101 | | negative acknowledge |
| 22 | SYN | 00010110 | | synchronous idle |
| 23 | ETB | 00010111 | | end of transmission |
| 24 | CAN | 00011000 | | cancel |
| 25 | EM | 00011001 | | end of medium |
| 26 | SUB | 00011010 | | substitute |
| 27 | ESC | 00011011 | | escape |
| 28 | FS | 00011100 | | file separator |
| 29 | GS | 00011101 | | group separator |
| 30 | RS | 00011110 | | record separator |
| 31 | US | 00011111 | | unit separator |
| 127 | DEL | 01111111 | | delete |

## Printable characters

| Dec. | Symbol | Binary | Dec. | Symbol | Binary | Dec. | Symbol | Binary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 32 | [space] | 00100000 | 64 | @ | 01000000 | 96 | ` | 01100000 |
| 33 | ! | 00100001 | 65 | A | 01000001 | 97 | a | 01100001 |
| 34 | " | 00100010 | 66 | B | 01000010 | 98 | b | 01100010 |
| 35 | # | 00100011 | 67 | C | 01000011 | 99 | c | 01100011 |
| 36 | $ | 00100100 | 68 | D | 01000100 | 100 | d | 01100100 |
| 37 | % | 00100101 | 69 | E | 01000101 | 101 | e | 01100101 |
| 38 | & | 00100110 | 70 | F | 01000110 | 102 | f | 01100110 |
| 39 | ' | 00100111 | 71 | G | 01000111 | 103 | g | 01100111 |
| 40 | ( | 00101000 | 72 | H | 01001000 | 104 | h | 01101000 |
| 41 | ) | 00101001 | 73 | I | 01001001 | 105 | i | 01101001 |
| 42 | * | 00101010 | 74 | J | 01001010 | 106 | j | 01101010 |
| 43 | + | 00101011 | 75 | K | 01001011 | 107 | k | 01101011 |
| 44 | , | 00101100 | 76 | L | 01001100 | 108 | l | 01101100 |
| 45 | - | 00101101 | 77 | M | 01001101 | 109 | m | 01101101 |
| 46 | . | 00101110 | 78 | N | 01001110 | 110 | n | 01101110 |
| 47 | / | 00101111 | 79 | O | 01001111 | 111 | o | 01101111 |
| 48 | 0 | 00110000 | 80 | P | 01010000 | 112 | p | 01110000 |
| 49 | 1 | 00110001 | 81 | Q | 01010001 | 113 | q | 01110001 |
| 50 | 2 | 00110010 | 82 | R | 01010010 | 114 | r | 01110010 |
| 51 | 3 | 00110011 | 83 | S | 01010011 | 115 | s | 01110011 |
| 52 | 4 | 00110100 | 84 | T | 01010100 | 116 | t | 01110100 |
| 53 | 5 | 00110101 | 85 | U | 01010101 | 117 | u | 01110101 |
| 54 | 6 | 00110110 | 86 | V | 01010110 | 118 | v | 01110110 |
| 55 | 7 | 00110111 | 87 | W | 01010111 | 119 | w | 01110111 |
| 56 | 8 | 00111000 | 88 | X | 01011000 | 120 | x | 01111000 |
| 57 | 9 | 00111001 | 89 | Y | 01011001 | 121 | y | 01111001 |
| 58 | : | 00111010 | 90 | Z | 01011010 | 122 | z | 01111010 |
| 59 | ; | 00111011 | 91 | [ | 01011011 | 123 | { | 01111011 |
| 60 | < | 00111100 | 92 | \ | 01011100 | 124 | \| | 01111100 |
| 61 | = | 00111101 | 93 | ] | 01011101 | 125 | } | 01111101 |
| 62 | > | 00111110 | 94 | ^ | 01011110 | 126 | ~ | 01111110 |
| 63 | ? | 00111111 | 95 | _ | 01011111 | | | |
