# Exercises

+   1. Write a program that reads a text file and converts its input to all lower case, producing a new file.

+   2. Write a program that removes all vowels from a file ("disemvowels"). For example, Once upon a time! becomes nc pn tm!. Surprisingly often, the result is still readable; try it on your friends.

+   3. Write a program called multi-input.cpp that prompts the user to enter several integers in any combination of octal, decimal, or hexadecimal, using the 0 and 0x base suffixes; interprets the numbers correctly; and converts them to decimal form. Then your program should output the values in properly spaced columns like this:

| 0x4 | hexadecimal | converts to | 67 | decimal |
| 0123 | octal | converts to | 83 | decimal |
| 65 | decimal | converts to | 65 | decimal |

+   4. Write a program that reads strings and for each string outputs the character classification of each character, as defined by the character classification functions presented in §11.6. Note that a character can have several classifications (e.g., x is both a letter and an alphanumeric).

+   5. Write a program that replaces punctuation with whitespace. For example, "– don’t use the as-if rule." becomes " don’t use the asif rule ".

+   6. Modify the program from the previous exercise so that it replaces “don’t with do not, can’t with cannot, etc.; leaves hyphens within words intact (so that we get “ do not use the as-if rule ”); and converts all characters to lower case.

+   7. Use the program from the previous exercise to make a dictionary (as an alternative to the approach in §11.7). Run the result on a multi-page text file, look at the result, and see if you can improve the program to make a better dictionary.

+   8. Split the binary I/O program from §11.3.2 into two: one program that converts an arbitrary text file into binary and one program that reads binary and converts it to text. Test these programs by comparing a text file with what you get by converting it to binary and back.

+   9. Write a function vector<string> split(const string& s) that returns a vector of whitespace-separated substrings from the argument s.

+   10. Write a function vector<string> split(const string& s, const string& w) that returns a vector of whitespace-separated substrings from the argument s, where whitespace is defined as “ordinary whitespace” plus the characters in w.

+   11. Reverse the order of characters in a text file. For example, asdfghjkl becomes lkjhgfdsa. Hint: “file open modes.”