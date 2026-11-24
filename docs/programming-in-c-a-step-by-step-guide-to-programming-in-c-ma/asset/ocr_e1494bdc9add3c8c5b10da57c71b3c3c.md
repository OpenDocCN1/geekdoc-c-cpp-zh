(Note, too, that the character you type to generate an end-of-file condition from the keyboard is *not* the same as the special EOF value returned by **getchar()**. The EOF value returned by **getchar()** is a code indicating that the input system has detected an end-of-file condition, whether it's reading the keyboard or a file or a magnetic tape or a network connection or anything else. In a disk file, at least, there is not likely to be any character in the file corresponding to EOF; as far as your program is concerned, EOF indicates the absence of any more characters to read.)

Another excellent thing to know when doing any kind of programming is how to terminate a runaway program. If a program is running forever waiting for input, you can usually stop it by sending it an end-of-file, as above, but if it's running forever *not* waiting for something, you'll have to take more drastic measures. Under Unix, control-C (or, occasionally, the DELETE key) will terminate the current program, almost no matter what. Under MS-DOS, control-C or control-BREAK will sometimes terminate the current program.

# Self Assessment Questions

+   13.getchar() function is an output function.(True/False)

+   14.In order to stop reading the input character, you can use a value called ____________.

# 3.7 Formatted Input and Output

Input data can be entered into the computer from a standard input device by means of the standard C library function **scanf()**. This function can be used to enter any combination of numerical values, single character and strings. The function returns the number of data items that have been entered successfully.

The syntax of scanf function is as follows:

```
scanf(control string, arg1, arg2, ...argn)
```