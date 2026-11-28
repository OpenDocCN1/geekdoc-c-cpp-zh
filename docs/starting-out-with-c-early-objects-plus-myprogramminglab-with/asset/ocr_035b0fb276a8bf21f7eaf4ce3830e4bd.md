# Program 13-3 (continued)

```
Program Output With Sample Input Shown in Bold
Enter two decimal numbers: 23 45[Enter]
The numbers in decimal: 23 45
The numbers in hexadecimal: 0x17 0x2d
The numbers in octal: 027 055
Enter two hexadecimal numbers: 17 2d[Enter]
You entered decimal 23 45
Enter two octal numbers: 27 55
You entered decimal 23 45
```

Recall that when a program writes data to an open file, the data does not go directly to the file. Instead, the data is stored in an output buffer associated with the file and is later transferred to the file in a process known as flushing the buffer. Usually the buffer is only flushed if it is full or when the file is closed. The `endl` and `flush` manipulators allow the programmer to flush the buffer at any time, hence forcing transfer of buffered data to the file. For example, the following statement flushes the buffer of an output stream:

```
outfile << flush;
```

The scientific manipulator causes floating-point numbers to be written out in scientific notation, that is, in the form d.dddEdd. The fill character is the character that is written when a printed number does not fill the entire field it is printed in. By default, the fill character is a blank. The programmer can specify a different fill character by using the setfill manipulator. For example,

```
outfile << setfill('*');
```

will make the percent character (%) the fill character.

# Checkpoint

+   13.1 Name three different C++ classes that can be used to create input streams.
+   13.2 Name three different C++ classes that can be used to create output streams.
+   13.3 What is the purpose of the second parameter to the file stream member function open?
+   13.4 Why is it important for a program to close an open file as soon as it is done using the file? Give two reasons.
+   13.5 Which file open flags causes all output to take place at the end of the file?
+   13.6 Which file open flag causes the contents of an existing file to be discarded and the file size reduced to zero?
+   13.7 What happens if `ios::out` is used by itself to open a file that does not exist?
+   13.8 What happens if `ios::out` is used by itself to open an existing file?
+   13.9 Write a sequence of C++ statements that reads in two numbers entered in octal format and separated by whitespace and prints their sum in octal.