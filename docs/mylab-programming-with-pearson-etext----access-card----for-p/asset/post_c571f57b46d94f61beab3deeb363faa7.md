
The exit statement shown earlier has nothing to do with classes and has nothing directly to do with streams, but it is often used in this context. The exit statement causes your program to end immediately. The exit function returns its argument to the operating system. To use the exit statement, your program must contain the following include directive:

```cpp
#include <cstdlib>
```

When using exit, your program must also contain the following, normally either at the start of the file or at the start of the function body that uses exit:

```cpp
using namespace std;
```

The function exit is a predefined function that takes a single integer argument. By convention, 1 is used as the argument if the call to exit was due to an error, and 0 is used otherwise. For our purposes, it makes no difference what integer you use, but it pays to follow this convention since it is important in more advanced programming.

## The exit Statement

The exit statement is written

```cpp
exit(Integer_Value);
```

When the exit statement is executed, the program ends immediately. Any Integer_Value may be used, but by convention, 1 is used for a call to exit that is caused by an error, and 0 is used in other cases. The exit statement is a call to the function exit, which is in the library with header file named cstdlib. Therefore, any program that uses the exit statement must contain the following directives:

```cpp
#include <cstdlib>
```

```cpp
using namespace std;
```

(These directives need not be given one immediately after the other. They are placed in the same locations as similar directives we have seen.)

UNIX and Windows use 1 for error and 0 for success, but other operating systems may reverse this convention. You should ask your instructor what values to use.

Display 6.2 contains the program from Display 6.1 rewritten to include tests to see if the input and output files were opened successfully. It processes files in exactly the same way as the program in Display 6.1. In particular, assuming that the file infile.dat exists and has the contents shown in Display 6.1, the program in Display 6.2 will create the file outfile.dat that is shown in Display 6.1. However, if there were something wrong and one of the calls to open failed, then the program in Display 6.2 would end and send an appropriate error message to the screen. For example, if there were no file named infile.dat, then the call to in_stream.open would fail, the program would end, and an error message would be written to the screen.

Notice that we used cout to output the error message; this is because we want the error message to go to the screen, as opposed to going to a file. Since this program uses cout to output to the screen (as well as doing file I/O), we have added an include directive for the header file iostream. (Actually, your program does not need to have #include <iostream> when the program has #include <fstream>, but it causes no problems to include it, and it reminds you that the program is using screen output in addition to file I/O.)

## Techniques for File I/O

As we already noted, the operators >> and << work the same for streams connected to files as they do for cin and cout. However, the programming style for file I/O is different from that for I/O using the screen and keyboard. When reading input from the keyboard, you should prompt for input and echo the input, like this:

```cpp
cout << "Enter the number: ";
cin >> the_number;
cout << "The number you entered is " << the_number;
```

When your program takes its input from a file, you should not include such prompt lines or echoing of input, because there is nobody there to read and respond to the prompt and echo. When reading input from a file, you must be certain the data in the file is exactly the kind of data the program expects. Your program then simply reads the input file assuming that the data it needs will be there when it is requested. If in_file is a stream variable that is connected to an input file and you wish to replace the previous keyboard/screen I/O shown with input from the file connected to in_file, then you would replace those three lines with the following line:

```cpp
in_file >> the_number;
```

You may have any number of streams opened for input or for output. Thus, a single program can take input from the keyboard and also take input from one or more files. The same program could send output to the screen and to one or more files. Alternatively, a program could take all of its input from the keyboard and send output to both the screen and a file. Any combination of input and output streams is allowed. Most of the examples in this book will use cin and cout to do I/O using the keyboard and screen, but it is easy to modify these programs so that the program takes its input from a file and/or sends its output to a file.

## DISPLAY 6.2 File I/O with Checks on open

```cpp
//Reads three numbers from the file infile.dat, sums the numbers,
//and writes the sum to the file outfile.dat.
#include <fstream>
#include <iostream>
#include <cstdlib>
int main( )
{
    using namespace std;
    ifstream in_stream;
    ofstream out_stream;
    in_stream.open("infile.dat");
    if (in_stream.fail( ))
    {
        cout << "Input file opening failed.\n";
        exit(1);
    }
    out_stream.open("outfile.dat");
    if (out_stream.fail( ))
    {
        cout << "Output file opening failed.\n";
        exit(1);
    }
    int first, second, third;
    in_stream >> first >> second >> third;
    out_stream << "The sum of the first 3\n"
       << "numbers in infile.dat\n"
       << "is " << (first + second+third)
       << endl;
    in_stream.close( );
    out_stream.close( );
    return 0;
}
```

## Screen Output (If the file infile.dat does not exist)

Input file opening failed.

## Summary of File I/O Statements

In this sample the input comes from a file with the directory name infile.dat, and the output goes to a file with the directory name outfile.dat.

- Place the following #include directives in your program file:

```cpp
#include <fstream>      <-- For file I/O
#include <iomanip>      <-- For cout
#include <cstdlib>      <-- For exit
```

- Choose a stream name for the input stream (for example, in_stream), and declare it to be a variable of type ifstream. Choose a stream name for the output file (for example, out_stream), and declare it to be of type ofstream:

```cpp
using namespace std;
ifstream in_stream;
ofstream out_stream;
```

- Connect each stream to a file using the member function open with the external file name as an argument. Remember to use the member function fail to test that the call to open was successful:

```cpp
in_stream.open("infile.dat");
if ( in_stream.fail() )
{
    cout << "Input file opening failed.\n";
    exit(1);
}
out_stream.open("outfile.dat");
if ( out_stream.fail() )
{
    cout << "Output file opening failed.\n";
    exit(1);
}
```

- Use the stream in_stream to get input from the file infile.dat just like you use cin to get input from the keyboard. For example:

```cpp
in_stream >> some_variable >> some_other_variable;
```

- Use the stream out_stream to send output to the file outfile.dat just like you use cout to send output to the screen. For example:

```cpp
out_stream << "some_variable = " << some_variable << endl;
```

- Close the streams using the function close:

```cpp
in_stream.close();
out_stream.close();
```

## SELF-TEST EXERCISES

- 1. Suppose you are writing a program that uses a stream called fin that will be connected to an input file, and a stream called fout that will be connected to an output file. How do you declare fin and fout? What #include directive, if any, do you need to place in your program file?

- 2. Suppose you are continuing to write the program discussed in the previous exercise and you want it to take its input from the file stuff1.dat and send its output to the file stuff2.dat. What statements do you need to place in your program in order to connect the stream fin to the file stuff1.dat and to connect the stream fout to the file stuff2.dat? Be sure to include checks to make sure that the openings were successful.

- 3. Suppose that you are still writing the same program that we discussed in the previous two exercises and you reach the point at which you no longer need to get input from the file stuff1.dat and no longer need to send output to the file stuff2.dat. How do you close these files?

- 4. Suppose you want to change the program in Display 6.1 so that it sends its output to the screen instead of the file outfile.dat. (The input should still come from the file infile.dat.) What changes do you need to make to the program?

- 5. What #include directive do you need to place in your program file if your program uses the function exit?

- 6. Continuing Self-Test Exercise 5, what does exit(1) do with its argument?

- 7. Suppose b1a is an object, dobedo is a member function of the object b1a, and dobedo takes one argument of type int. How do you write a call to the member function dobedo of the object b1a using the argument ??

- 8. What characteristics of files do ordinary program variables share? What characteristics of files are different from ordinary variables in a program?

- 9. Name at least three member functions associated with an iostream object, and give examples of usage of each.

- 10. A program has read half of the lines in a file. What must the program do to the file to enable reading the first line a second time?

- 11. In the text it says "a file has two names." What are the two names? When is each name used?
