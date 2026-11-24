After all the data has been read, the application should print a message indicating the time remaining on the CD.

The output should be in the form of a table with columns and headings written on a file. For example:

| Song Number | Song Time Minutes | Song Time Seconds | Total Time Minutes | Total Time Seconds |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 5 | 10 | 5 | 10 |
| 2 | 7 | 42 | 12 | 52 |
| 5 | 4 | 19 | 17 | 11 |
| 3 | 4 | 33 | 21 | 44 |
| 4 | 10 | 27 | 32 | 11 |
| 6 | 8 | 55 | 41 | 6 |
| 7 | 5 | 0 | 46 | 6 |
| \multicolumn{5}{|c|}{There are 33 minutes and 54 seconds of space left on the 80-minute CD.} |

Note that the output converts the input from seconds to minutes and seconds. Use meaningful variable names, proper indentation, and appropriate comments. Thoroughly test the program using your own data sets.

+   7. A palindrome is a phrase that reads the same both forward and backward. Write a C++ program that reads a line from cin, prints its characters in reverse order to cout, and then pronounces judgment on whether the input line is a palindrome. For example, here are two sample runs of the program:

```
Enter string: able was I ere I saw elba
able was I ere I saw elba
is a palindrome.
Enter string: madam I'm adam
madam I'm adam
is not a palindrome
```

Hint: Use the substr function within a loop to extract and print the characters one by one from the string, starting at the end of the string; at the same time, extract the corresponding character starting at the beginning of the string to compare with it.

Use a prompting message, meaningful variable names, proper indentation, and appropriate comments. Thoroughly test the program using your own data sets.

+   8. You're working for a company that's building an email list from files of mail messages. Your boss would like you to write a program that reads a file called mail.dat, and that outputs every string containing the @ sign to file addresses.dat. For the purpose of this project, a string is defined as it is by the C++ stream reader—a contiguous sequence of non-whitespace characters. Given the data

```
From: sharon@marzipan.edu
Date: Wed, 13 Aug 2003 17:12:33 EDT
Subject: Re: hi
To: john@meringue.com
John,
Dave's email is dave_smith@icing.org.
ttyl,
sharon
```