it with a different algorithm. Or we could read the experimental data resulting from some measurement, analyze them with a program, represent them graphically, and finally, compute quantities which cannot be measured in a direct way. In this Section we explain how to read and write data to a file in the C language. The concept of a pointer is essential to access a file to either read or write on it.

In C, a file is considered to be a sequence of bytes. A file can be of the formatted type, also called text file, or the binary type. The bytes of a formatted file are interpreted as characters represented by the corresponding ASCII code. Such a file may be structured in lines defined as sequences of zero or more characters followed by the character newline, \n (ASCII code 10). It is possible to visualize formatted files directly on the screen by means of operating system commands (such as cat in UNIX/Linux and type in the prompt of the Windows commands). They can also be directly modified with an editor program. Instead, a binary, non formatted file contains a sequence of bytes whose meaning is defined when the file is being written. A binary file can be read with a program. If an editor is used, it generally results to be incomprehensible. In C a binary file containing characters is considered a text file (this is not the case in other programming languages). Bear in mind that a program interprets the content of a file in a correct way only if it knows its format, i.e., both the type of file (formatted or binary), as its internal structure (type of variables, their layout, etc.). Nevertheless, a text file is generally comprehensible even if a detailed description of its format is lacking. Instead, for a binary file a detailed description must be supplied along with it.

In C, any operation on a file occurs by means of a pointer of a special type, called pointer to file, as in

```
FILE *fp;
```

The variable fp is a pointer (recognizable by the presence of the character ■ in its declaration) to the type FILE; the use of uppercase letters for the type FILE is mandatory. A file pointer such as fp is often called a stream or channel. Once it has been declared, a file pointer takes on a value only after a function opening the file has been called, as in the following code

```
FILE *fp;
fp = fopen("myfile.dat", "r");
```