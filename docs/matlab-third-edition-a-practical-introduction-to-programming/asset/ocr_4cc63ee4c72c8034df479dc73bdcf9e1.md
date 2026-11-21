+   5. Create three cell array variables that store people's names, verbs, and nouns. For example:
+   ```
+   names = ['Harry', 'Xavier', 'Sue'];
+   verbs = ['loves', 'eats'];
+   nouns = ['baseballs', 'rocks', 'sushi'];
+   ```
+   Write a script that will initialize these cell arrays and then print sentences using one random element from each cell array (e.g. 'Xavier eats sushi').

+   6. Write a script that will prompt the user for strings and read them in, store them in a cell array in a loop, and then print them out.

+   7. Write a function convstrs that will receive a cell array of strings and a character 'u' or 'l'. If the character is 'u' it will return a new cell array with all of the strings in uppercase. If the character is 'l' it will return a new cell array with all of the strings in lowercase. If the character is neither 'u' nor 'l', or if the cell array does not contain all strings, the cell array that is returned will be identical to the input cell array.

+   8. Write a function buildstr that will receive a character and a positive integer n. It will create and return a cell array with strings of increasing lengths, from 1 to n integer n. It will build the strings with successive characters in the ASCII encoding.
+   ```
+   >> buildstr('a', 4)
+   ans =
+   'a' 'ab' 'abc' 'abcd'
+   ```

+   9. Write a script that will create and display a cell array, it will loop to store strings of lengths 1, 2, 3, and 4. The script will prompt the user for the strings. It will error-check, and print an error message and repeat the prompt if the user enters a string with an incorrect length.

+   10. Write a script that will loop three times, each time prompting the user for a vector, and will store the vectors in elements in a cell array. It will then loop to print the lengths of the vectors in the cell array.

+   11. Create a cell array variable that would store for a student his or her name, university ID number, and grade point average (GPA). Print this information.

+   12. Create a structure variable that would store for a student his or her name, university ID number, and GPA. Print this information.

+   13. A complex number is a number of the form a + ib, where a is called the real part, b is called the imaginary part, and i = \sqrt{-1}. Write a script that prompts the user to enter values for the real and imaginary parts, and stores them in a structure variable. It then prints the complex number in the form a + ib. The script should just print the value of a, then the string '+ i', and then the value of b. For example, if the script is named compnumstruct, running it would result in:
+   ```
+   >> compnumstruct
+   Enter the real part: 2.1
+   Enter the imaginary part: 3.3
+   The complex number is 2.1 + i3.3
+   ```