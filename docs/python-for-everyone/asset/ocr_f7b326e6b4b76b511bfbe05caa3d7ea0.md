P7.13 Write a program that asks the user to input a set of floating-point values. When the user enters a value that is not a number, give the user a second chance to enter the value. After two chances, quit reading input. Add all correctly specified values and print the sum when the user is done entering data. Use exception handling to detect improper inputs.

P7.14 Using the mechanism described in Special Topic 7.4, write a program that reads all data from a web page and writes them to a file. Prompt the user for the web page URL and the file.

P7.15 Using the mechanism described in Special Topic 7.4, write a program that reads all data from a web page and prints all hyperlinks of the form
<a href="link">link text</a>
Extra credit if your program can follow the links that it finds and find links in those web pages as well. (This is the method that search engines such as Google use to find web sites.)

P7.16 In order to read a web page (Special Topic 7.4), you need to know its character encoding (Special Topic 7.3). Write a program that has the URL of a web page as a command-line argument and that fetches the page contents in the proper encoding. Determine the encoding as follows:
1. After calling urlopen, call input.headers["content-type"]. You may get a string such as "text/html; charset=windows-1251". If so, use the value of the charset attribute as the encoding.
2. Read the first line using the "latin_1" encoding. If the first two bytes of the file are 254 255 or 255 254, the encoding is "utf-16". If the first three bytes of the file are 239 187 191, the encoding is "utf-8".
3. Continue reading the page using the "latin_1" encoding and look for a string of the form
encoding=...
or
charset=...
If you found a match, extract the character encoding (discarding any surrounding quotation marks) and re-read the document with that encoding.
If none of these applies, write an error message that the encoding could not be determined.

P7.17 Write a program that reads the country data in the file worldpop.txt (included with the book's source code). Do not edit the file. Use the following algorithm for processing each line: Add non-white space characters to the country name. When you encounter a white space, locate the next non-white space character. If it is not a digit, add a space and that character to the country name. Otherwise, read the rest of the number as a string, add the first digit, and convert to a number. Print the total of all country populations (except the entry "European Union").

P7.18 Write a program copyfile that copies one file to another. The file names are specified on the command line. For example,
copyfile report.txt report.sav