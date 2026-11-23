
## Answers to Self-Test Exercises

- 1. The following two are equivalent to each other (but not equivalent to any others):

```
char string_var[10] = "Hello";
char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
```

The following two are equivalent to each other (but not equivalent to any others):

```
char string_var[6] = "Hello";
char string_var[] = "Hello";
```

The following is not equivalent to any of the others:

```
char string_var[10] = {'H', 'e', 'l', 'l', 'o'};
```

- 2. "DoBeDo to you"

- 3. The declaration means that string_var has room for only six characters (including the null character '\0'). The function strcat does not check that there is room to add more characters to string_var, so strcat will write all the characters in the string "and Good-bye." into memory, even though that requires more memory than has been assigned to string_var. This means that memory that should not be changed will be changed. The net effect is unpredictable, but bad.

- 4. If strlen were not already defined for you, you could use the following definition:

```
int strlen(const char str[])
//Precondition: str contains a string value terminated
//with '\0'.
//Returns the number of characters in the string str (not
//counting '\0').
{
    int index = 0;
    while (str[index] != '\0')
        index++;
    return index;
}
```

- 5. The maximum number of characters is five because the sixth position is needed for the null terminator ('\0').

- 6. a. 1
  - b. 1
  - c. 5 (including the '\0')
  - d. 2 (including the '\0')
  - e. 6 (including the '\0')

- 7. These are *not equivalent*. The first of these places the null character '\0' in the array after the characters 'a', 'b', and 'c'. The second only assigns the successive positions 'a', 'b', and 'c' but does not put a '\0' anywhere.

- 8. 
```
int index = 0;
while ( our_string[index] != '\0' )
{
    our_string[index] = 'X';
    index++;
}
```

- 9. a. If the C-string variable does not have a null terminator, '\0', the loop can run beyond memory allocated for the C string, destroying the contents of memory there. To protect memory beyond the end of the array, change the *while* condition as shown in (b).

  b. 
```
while( our_string[index] != '\0' && index < SIZE )
```

- 10. 
```
#include <cstring>
//needed to get the declaration of strcpy
...
strcpy(a_string, "Hello");
```

- 11. I did it my way!

- 12. The string "good, I hope." is too long for a_string. A chunk of memory that doesn't belong to the array a_string will be overwritten.

- 13. 
```
Enter some input:
The
time is now.
The-time END OF OUTPUT
```

- 14. 
```
The complete dialogue is as follows:
Enter a line of input:
May the hair on your toes grow long and curly.
May t- END OF OUTPUT
```

- 15. 
```
A string<END OF OUTPUT
```

- 16. 
```
A string is a joy forever!<END OF OUTPUT
```

- 17. The complete dialogue is
Enter a line of input:
Hello friend!
Equal

Remember, cin stops reading when it reaches a whitespace character such as a blank.

## PROGRAMMING PROJECTS

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_517_0.png)

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. Write a program that reads in a sentence of up to 100 characters and output the sentence with spacing corrected and with letters corrected for capitalization. In other words, in the output sentence, all strings of two or more blanks should be compressed to a single blank. The sentence should start with an uppercase letter but should contain no other uppercase letters. Do not worry about proper names; if their first letters are changed to lowercase, that is acceptable. Treat a line break as if it were a blank, in the sense that a line break and any number of blanks were compressed to a single blank. Assume that the sentence ends with a period and contains no other periods. For example, the input

```
the Answer to life, the Universe, and everything
IS 42.
```

should produce the following output:

```
The answer to life, the universe, and everything is 42.
```

- 2. Write a program that will read in a line of text and output the number of words in the line and the number of occurrences of each letter. Define a word to be any string of letters that is delimited at each end by either whitespace, a period, a comma, or the beginning or end of the line. You can assume that the input consists entirely of letters, whitespace, commas, and periods. When outputting the number of letters that occur in a line, be sure to count upper- and lowercase versions of a letter as the same letter. Output the letters in alphabetical order and list only those letters that do occur in the input line. For example, the input line

```
I say Hi.
```

should produce output similar to the following:

```
3 words
1 a
1 h
2 i
2 s
1 y
```

- 3. Give the function definition for the function with the following function declaration. Embed your definition in a suitable test program.

```
void get_double(double& input_number);
//Postcondition: input_number is given a value
//(that the user approves of.
```

You can assume that the user types in the input in normal everyday notation, such as 23.789, and does not use e-notation to type in the number. Model your definition after the definition of the function get_int given in Display 8.3 so that your function reads the input as characters, edits the string of characters, and converts the resulting string to a number of type double. You will need to define a function like read_and_clean that is more sophisticated than the one in Display 8.2, since it must cope with the decimal point. This is a fairly easy project. For a more difficult project, allow the user to enter the number in either the normal everyday notation, as discussed above, or in e-notation. Your function should decide whether or not the input is in e-notation by reading the input, not by asking the user whether she or he will use e-notation.

- 4. Write a program that reads a person's name in the following format: first name, then middle name or initial, and then last name. The program then outputs the name in the following format:

```
Last_Name, First_Name Middle_Initial.
```

For example, the input

```
Mary Average User
```

should produce the output:

```
User, Mary A.
```

The input

```
Mary A. User
```

should also produce the output:

```
User, Mary A.
```

Your program should work the same and place a period after the middle initial even if the input did not contain a period. Your program should allow for users who give no middle name or middle initial. In that case, the output, of course, contains no middle name or initial. For example,

Mary User
should produce the output
User, Mary

If you are using C strings, assume that each name is at most 20 characters long. Alternately, use the class string.

(Hint: You may want to use three string variables rather than one large string variable for the input. You may find it easier to not use getline. )

- 5. Write a program that reads in a line of text and replaces all four-letter words with the word “love”. For example, the input string

I hate you, you dodo!
should produce the output
I love you, you love!

Of course, the output will not always make sense. For example, the input string

John will run home.
should produce the output
Love love run love.

If the four-letter word starts with a capital letter, it should be replaced by “Love,” not by “love”. You need not check capitalization, except for the first letter of a word. A word is any string consisting of the letters of the alphabet and delimited at each end by a blank, the end of the line, or any other character that is not a letter. Your program should repeat this action until the user says to quit.

- 6. Write a program that reads in a line of text and outputs the line with all the digits in all integer numbers replaced with ‘x’. For example,

Input:
My userID is john17 and my 4 digit pin is 1234 which is secret.
Output:
My userID is john17 and my x digit pin is xxxx which is secret.
