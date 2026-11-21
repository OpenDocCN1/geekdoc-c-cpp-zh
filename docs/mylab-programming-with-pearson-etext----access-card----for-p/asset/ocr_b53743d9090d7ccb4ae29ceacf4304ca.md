read_and_clean that is more sophisticated than the one in Display 8.2, since it must cope with the decimal point. This is a fairly easy project. For a more difficult project, allow the user to enter the number in either the normal everyday notation, as discussed above, or in e-notation. Your function should decide whether or not the input is in e-notation by reading the input, not by asking the user whether she or he will use e-notation.

+   4. Write a program that reads a person's name in the following format: first name, then middle name or initial, and then last name. The program then outputs the name in the following format: Last_Name, First_Name Middle_Initial.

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

Your program should work the same and place a period after the middle initial even if the input did not contain a period. Your program should allow for users who give no middle name or middle initial. In that case, the output, of course, contains no middle name or initial. For example, the input

```
Mary User
```

should produce the output

```
User, Mary,
```

If you are using C strings, assume that each name is at most 20 characters long. Alternatively, use the class string.

> (Hint: You may want to use three string variables rather than one large string variable for the input. You may find it easier to not use getline.)

+   5. Write a program that reads in a line of text and replaces all four-letter words with the word “love”. For example, the input string

```
I hate you, you dodo!
```