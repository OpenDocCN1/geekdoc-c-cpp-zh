When you use cout to display a string, as in the statement cout << firstName, cout begins to display characters at the memory address firstName, and continues to display characters until it encounters a NULL. Whether you write cout << firstName; (output starting at firstName) or cout << &firstName[0]; (output starting at the address of the first character of firstName), the output is the same. Output for each statement starts at the beginning address of the array named firstName, and prints characters until the NULL is encountered. If you destroy the NULL at the end of firstName, perhaps by making a statement such as firstName[4] = 'X', then the results of cout << firstName; are unpredictable. The next NULL might be stored at the next byte of memory, or it might be hundreds or thousands of bytes away. C++ prints every character, starting at the beginning address, until it encounters the NULL.

> >> If you create a firstName string and initialize it to "Mary", and then use the C++ statement cout << firstName[0];, the output is only the character 'M'. Without using the address operator, each element in the character array is just a character.

> >> If you create a firstName string and initialize it to "Mary", and then use the C++ statement cout << firstName[1];, the output is 'a'. Output begins at the address of firstName[1] (the 'a'), and continues until the NULL (the next character after the 'y').

You can easily provide more space than the characters in a string require. For example, you might declare a string to be 15 characters so it can store longer and shorter names at different times. The statement char firstName[15] = {"Mary"}; assigns 'M' to firstName[0], 'a' to firstName[1], and so on, just as in the string declared with five characters. The last character assigned is the NULL character, which is assigned to firstName[4]. The difference is that with this string, positions 5 through 14 are unused. The statement cout << firstName; still displays the first four letters of "Mary" and stops at the NULL.

# SPECIAL STRING-HANDLING PROBLEMS WHEN USING CHARACTER ARRAYS

When strings are declared as character arrays, using them presents some special handling problems. These problems occur when you:

+   - try to input a string value that includes whitespace
+   - try to assign one string to another using the assignment operator
+   - try to compare strings using the comparison operator
+   - exceed the bounds of an array

# PITFALL: TRYING TO INPUT A STRING VALUE INCLUDING WHITESPACE

When you use the cin statement with a string, cin stops adding characters to the string when it encounters whitespace. Often, this means that cin stops when the user presses the Enter key, but cin also stops when the user presses the spacebar or the Tab key. Consider the