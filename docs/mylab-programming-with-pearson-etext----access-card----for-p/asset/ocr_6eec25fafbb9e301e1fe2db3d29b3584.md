+   21. The maximum number of characters that can be typed in for a string variable is one less than the declared size. Here the value is 20.

+   22. The statement
+   
+   `cin >> c;`
+   
+   reads the next `nonwhite` character, whereas
+   
+   `cin.get(c);`
+   
+   reads the next character whether the character is nonwhite or not.

+   23. The two statements are equivalent. Both of the statements output the value
+   of the variable c.

+   24. The character that is “put back” into the input stream with the member
+   function putback need not be the last character read. If your program reads
+   an ‘a’ from the input stream, it can use the putback function to put back
+   a ‘b’. (The text in the input file will not be changed by putback, although
+   your program will behave as if the text in the input file had been changed.)

+   25. The complete dialogue is

![](bbox=[0.18, 0.46, 0.44, 0.51])

+   26. The complete dialogue is

![](bbox=[0.18, 0.55, 0.44, 0.6])

Note that the output is simply every other character of the input, and note
that the blank is treated just like any other character.

+   27. The complete dialogue is

![](bbox=[0.18, 0.69, 0.44, 0.74])

Be sure to note that only the ‘1’ in the input string 10 is output. This is because
cin.get is reading characters, not numbers, and so it reads the input 10 as the
two characters, ‘1’ and ‘0’. Since this code is written to echo only every other
character, the ‘0’ is not output. Since the ‘0’ is not output, the next character,
which is a blank, is output, and so there is one blank in the output. Similarly,
only one of the two ‘1’ characters in 11 is output. If this is unclear, write the
input on a sheet of paper and use a small square for the blank in the input. Then,
cross out every other character, the output shown above is what is left.