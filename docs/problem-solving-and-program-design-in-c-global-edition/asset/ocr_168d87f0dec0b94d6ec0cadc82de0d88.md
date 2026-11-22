text files and those accessing binary files, it is easy to use the wrong library function with a file pointer. In a program that manipulates both file types, choose names for your file pointers that remind you of the type of file accessed. For example, you could choose names containing “_txt_” for text file pointers and names containing “_bin_” for binary file pointers.

It is also critical that you remember that library functions `fscanf`, `fprintf`, `getc`, and `putc` must be used for text I/O only; functions `fread` and `fwrite` are applied exclusively to binary files. You should have the summary table in this chapter handy for reference when you are using these functions to help keep straight the order of their arguments. The fact that `fprintf`, `fscanf`, and `getc` take the file pointer as their first argument while `putc`, `fread`, and `fwrite` take it as the last argument is definitely confusing at first.

If you are permitting the program user to enter the name of a file to process, you will have two variables identifying the file—one to hold its name (a character string) and one to hold the pointer for file access. It is essential to remember that the only file operation in which the file _name_ is used is the call to `fopen`. Keep in mind that opening a file for output by calling `fopen` with a second argument of “w” or “wb” typically results in a loss of any existing file whose name matches the first argument.

It is easy to forget that binary files cannot be created, viewed, or modified using an editor or word processor program. Rather, they must be created and interpreted by a program that reads values into or writes values from variables of the same type as the binary file’s elements.

# Chapter Review

+   1. Text files are continuous streams of character codes that can be viewed as broken into lines by the newline character.
+   2. Processing text files requires the transfer of sequences of characters between main memory and disk storage.
+   3. In order to be processed as numbers, character strings taken as input from a text file must be converted to a different format such as `int` or `double` for storage in memory. Output of numeric values to a text file requires conversion of the internal formats back to a sequence of characters.
+   4. Binary files permit storage of information using a computer’s internal data format. Neither time nor accuracy is lost through conversion of values transferred between main and secondary storage.
+   5. Binary files cannot be created using a word processor and are not meaningful when displayed on the screen or printed.