A possible dialogue for this code is

Enter the file name (maximum of 15 characters):
myfile.dat
OK, I will edit the file myfile.dat

Once your program has read the name of a file into a string variable, such as the variable file_name, it can use this string variable as the argument to the member function open. For example, the following will connect the input-file open stream in_stream to the file whose name is stored in the variable file_name (and will use the member function fail to check whether the opening was successful):

String variables as arguments to open

```
ifstream in_stream;
in_stream.open(file_name);
if (in_stream.fail( ))
{
   cout << "Input file opening failed.\n";
   exit(1);
}
```

Note that when you use a string variable as an argument to the member function open, you do not use any quotes.

In Display 6.4 we have rewritten the program in Display 6.2 so that it takes its input from and sends its output to whatever files the user specifies. The input and output file names are read into the string variables in_file_name and out_file_name and then these variables are used as the arguments in calls to the member function open. Notice the declaration of the string variables. You must include a number in square brackets after each string variable name, as we did in Display 6.4.

Warning!

String variables are not ordinary variables and cannot be used in all the ways you can use ordinary variables. In particular, you cannot use an assignment statement to change the value of a string variable.

# 6.2 TOOLS FOR STREAM I/O

> > You shall see them on a beautiful quarto page, where a neat rivulet of text
> > shall meander through a meadow of margin.
> >
> > RICHARD BRINSLEY SHERIDAN, The School for Scandal

# Formatting Output with Stream Functions

The layout of a program's output is called the format of the output. In C++ you can control the format with commands that determine such details as the number of spaces between items and the number of digits after the decimal point. You already used three output formatting instructions when you learned the formula for outputting dollar amounts of money in the