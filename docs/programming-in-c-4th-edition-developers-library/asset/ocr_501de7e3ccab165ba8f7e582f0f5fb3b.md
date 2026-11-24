```
return 0;
}
```

# Program 15.5 Output

![](bbox=[0.11, 0.19, 0.39, 0.21])

```
Enter name of file to be copied: copyme
Enter name of output file: here
File has been copied.
```

Now examine the contents of the file here. The file should contain the same three lines of text as contained in the copyme file.

The scanf() function call in the beginning of the program is given a field-width count of 63 just to ensure that you don't overflow your inName or outName character arrays. The program then opens the specified input file for reading and the specified output file for writing. If the output file already exists and is opened in write mode, its previous contents are overwritten on most systems.

If either of the two fopen() calls is unsuccessful, the program displays an appropriate message at the terminal and proceeds no further, returning a nonzero exit status to indicate the failure. Otherwise, if both opens succeed, the file is copied one character at a time by means of successive getc() and putc() calls until the end of the file is encountered. The program then closes the two files and returns a zero exit status to indicate success.

# The feof Function

To test for an end-of-file condition on a file, the function feof() is provided. The single argument to the function is a FILE pointer. The function returns an integer value that is nonzero if an attempt has been made to read past the end of a file, and is zero otherwise. So, the statements

![](bbox=[0.11, 0.74, 0.39, 0.76])

```
if ( feof (inFile) ) {
    printf ("Ran out of data.\n");
    return 1;
}
```

have the effect of displaying the message "Ran out of data" at the terminal if an end-of-file condition exists on the file identified by inFile.

Remember, feof() tells you that an attempt has been made to read past the end of the file, which is not the same as telling you that you just read the last