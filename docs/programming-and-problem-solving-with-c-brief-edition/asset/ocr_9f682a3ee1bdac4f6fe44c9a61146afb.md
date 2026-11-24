enclosed in single quotes (apostrophes). The C++ compiler needs the quotes to differentiate, say, between the character data 'B' and the integer value 8 because the two are stored differently inside the machine. Notice also that the blank, ' ', is a valid character.1

You wouldn't want to add the character 'A' to the character 'B' or subtract the character '3' from the character '8', but you might want to compare character values. Each character set has a collating sequence, a predefined ordering of all the characters. Although this sequence varies from one character set to another, 'A' always compares less than 'B', 'B' less than 'C', and so forth. Also, '1' compares less than '2', '2' less than '3', and so on. None of the identifiers in the LeapYear program is of type char.

# The String Data Type

Whereas a value of type char is limited to a single character, a string is a sequence of characters, such as a word, name, or sentence, enclosed in double quotes. For example, the following are strings in C++:

"Problem Solving" "C++" "Programming and " . " "

A string must be typed entirely on one line. For example, the string

"This string is invalid because it is typed on more than one line."

is not valid because it is split across two lines. In this situation, the C++ compiler issues an error message at the first line. The message may say something like UNTERMINATED STRING, depending on the particular compiler.

The quotes are not considered to be part of the string but are simply there to distinguish the string from other parts of a C++ program. For example, "amount" (in double quotes) is the character string made up of the letters a, m, o, u, n, t, and t in that order. By contrast, amount (without the quotes) is an identifier, perhaps the name of a place in memory. The symbols "12345" represent a string made up of the characters 1, 2, 3, 4, and 5 in that order. If we write 12345 without the quotes, it is an integer quantity that can be used in calculations.

A string containing no characters is called the null string (or empty string). We write the null string using two double quotes with nothing (not even spaces) between them:

""

The null string is not equivalent to a string of spaces; it is a special string that contains no characters.

To work with string data, this book uses a data type named string. This data type is not part of the C++ language (that is, it is not a built-in type). Rather, string is a programmer-defined type that is supplied by the C++ standard library, a large collection of prewritten functions and data types that any C++ programmer can use. Operations on string data include comparing the values of strings, searching a string for a particular character, and joining one string to another. We look at some of these operations later in this chapter and cover additional string operations in subsequent chapters. None of the identifiers in the LeapYear program is of type string, although string values are used directly in several places in the program.