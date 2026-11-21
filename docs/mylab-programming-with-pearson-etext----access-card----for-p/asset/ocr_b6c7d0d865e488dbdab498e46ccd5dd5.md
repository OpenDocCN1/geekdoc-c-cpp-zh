# SELF-TEST EXERCISES

34. Suppose ins is a file input stream that has been connected to a file with the member function open. Suppose your program has just read the last character in the file. At this point, would ins.eof( ) evaluate to true or false?

35. Write the definition for a void function called text_to_screen that has one formal parameter called file_stream that is of type ifstream. The precondition and postcondition for the function are as follows:

```
//Precondition: The stream file_stream has been connected
//to a file with a call to the member function open.
//Postcondition: The contents of the file connected to
//file_stream have been copied to the screen character by
//character, so that the screen output is the same as the
//contents of the text in the file.
//(This function does not close the file.)
```

# PROGRAMMING EXAMPLE Editing a Text File

The program discussed here is a very simple example of text editing applied to files. It might be used by a software firm to update its advertising literature. The firm has been marketing compilers for the C programming language and has recently introduced a line of C++ compilers. This program can be used to automatically generate C++ advertising material from the existing C advertising material. The program takes its input from a file that contains advertising copy that says good things about C and writes similar advertising copy about C++ in another file. The file that contains the C advertising copy is called cad.dat, and the new file that receives the C++ advertising copy is called cplusad.dat. The program is shown in Display 6.8.

The program simply reads every character in the file cad.dat and copies the characters to the file cplusad.dat. Every character is copied unchanged, except that when the uppercase letter 'C' is read from the input file, the program writes the string 'C++' to the output file. This program assumes that whenever the letter 'C' occurs in the input file, it names the C programming language; thus, this change is exactly what is needed to produce the updated advertising copy.

Notice that the line breaks are preserved when the program reads characters from the input file and writes the characters to the output file. The new-line character '\n' is treated just like any other character. It is read from the input file with the member function get, and it is written to the output file using the insertion operator <<. We must use the member function get to