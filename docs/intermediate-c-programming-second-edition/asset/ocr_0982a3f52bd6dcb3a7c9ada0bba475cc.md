```
printf("The name of the file is %s.\n", argv[1]);
do
{
    ch = fgetc(fptr);
    if (ch != EOF)
    {
        counter ++;
    }
} while (ch != EOF);
fclose(fptr);
printf("The file has %d characters.\n", counter);
return EXIT_SUCCESS;
}
```

Calling fopen does not always succeed. There are many reasons why fopen can fail. For example, the file may not exist, or the user running the program may not have permission to open the file. When fopen fails, it returns NULL. It is important to check whether fopen returns NULL before reading or writing. After opening a file, fgetc can be used to read the characters one by one. A file is a stream. After calling fopen, the stream starts from the first character of the file and ends with EOF (End Of File). EOF is a special character that does not actually exist in the file. Each time fgetc is called, one character is taken out of the stream. After calling fgetc enough times, all the characters have been read. Finally, the end of file character EOF is reached.

This program counts the number of characters. A character may be a character (a' to 'z' or 'A' to 'Z'), a digit ('0' to '9'), a punctuation mark (such as ';' and ';'), space, or an invisible character. At the end of each line, a new line character ('\n') is also counted. When the program attempts to read beyond the end of the file, fgetc returns EOF defined in stdio.h. If we search EOF using Linux' grep command:

```
$ grep EOF /usr/include/stdio.h
# define EOF (-1)
```

The value of EOF is -1. If fgetc gets one character, why does line 7 use int for ch? Should it be char ch? The manual for fgetc says, "fgetc() reads the next character from stream and returns it as an unsigned char cast to an int, or EOF on end of file or error." The fgetc function reads one character from a file. This character is treated as an unsigned character because ASCII (American Standard Code for Information Interchange) has only positive values. Unsigned characters can have values between 0 and 255 inclusively. The function then casts the character to an integer. This is necessary because EOF is negative and is not an unsigned character. Thus fgetc returns -1, or 0 to 255. This guarantees that EOF can be distinguished from the valid characters that are actually in the file. At line 7 ch must be int. Both char and unsigned char are wrong.

Another way to detect the end of file is by calling the function feof. This function returns a non-zero value if the end of file has been reached. Thus we can replace line 22 by:

```
while ( ! feof(fptr) )
```

and remove while ( ch != EOF ); at line 29.

This program reports the number of characters in the file. Suppose that the source for this program is in the file file2.c and we compile and execute it like so: