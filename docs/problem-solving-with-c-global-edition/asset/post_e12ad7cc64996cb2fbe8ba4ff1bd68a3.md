
## Sample Dialogue

![](img/c90b04008604404dac5baf37159858ca_352_0.png)

## Screen Output

```
Opening data.txt for appending.
End of appending to file.
```

The second argument ios::app is a special constant that is defined in iostream and so requires the following include directive:

```
#include <iostream>
```

Your program should also include the following, normally either at the start of the file or at the start of the function body that uses ios::app:

```
using namespace std;
```

## File Names as Input (Optional)

Thus far, we have written the literal file names for our input and output files into the code of our programs. We did this by giving the file name as the argument to a call to the function open, as in the following example:

```
in_stream.open("infile.dat");
```

This can sometimes be inconvenient. For example, the program in Display 6.2 reads numbers from the file infile.dat and outputs their sum to the file outfile.dat. If you want to perform the same calculation on the numbers in another file named infile2.dat and write the sum of these numbers to another file named outfile2.dat, then you must change the file names in the two calls to the member function open and then recompile your program. A preferable alternative is to write your program so that it asks the user to type in the names of the input and output files. This way your program can use different files each time it is run.

## Appending to a File

If you want to append data to a file so that it goes after any existing contents of the file, open the file as follows.

### SYNTAX

```
Output_Stream.open(File_Name, ios::app);
```

### EXAMPLE

```
ofstream outStream;
outStream.open("important.txt", ios::app);
```

A file name is a string and we will not discuss string handling in detail until Chapter 8. However, it is easy to learn enough about strings so that you can write programs that accept a file name as input. A string is just a sequence of characters. We have already used string values in output statements such as the following:

```
cout << "This is a string.";
```

We have also used string values as arguments to the member function open. Whenever we write a literal string, as in the cout statement shown, you must place the string in double quotes.

In order to read a file name into your program, you need a variable that is capable of holding a string. We discuss the details of strings in Chapter 8, but for now we will cover just enough to store a file name. A variable to hold a string value is declared as in the following example:

```
char file_name[16];
```

This declaration is the same as if you had declared the variable to be of type char, except that the variable name is followed by an integer in square brackets that specifies the maximum number of characters you can have in a string stored in the variable. This number must be one greater than the maximum number of characters in the string value. So, in our example, the variable file_name can contain any string that contains 15 or fewer characters. The name file_name can be replaced by any other identifier (that is not a keyword), and the number 16 can be replaced by any other positive integer.

You can input a string value to a string variable the same way that you input values of other types. For example, consider the following piece of code:

```
cout << "Enter the file name (maximum of 15 characters):\n";
cin >> file_name;
cout << "Ok, I will edit the file " << file_name << endl;
```

A possible dialogue for this code is

![](img/c90b04008604404dac5baf37159858ca_354_0.png)

### String variables as arguments to open

Once your program has read the name of a file into a string variable, such as the variable file_name, it can use this string variable as the argument to the member function open. For example, the following will connect the input-file stream in_stream to the file whose name is stored in the variable file_name (and will use the member function fail to check whether the opening was successful):

```
ifstream in_stream;
in_stream.open(file_name);
if (in_stream.fail())
    cout << "Input file opening failed.\n";
    exit(1);
}
```

Note that when you use a string variable as an argument to the member function open, you do not use any quotes.

In Display 6.6 we have rewritten the program in Display 6.2 so that it takes its input from and sends its output to whatever files the user specifies. The input and output file names are read into string variables in_file_name and out_file_name and then these variables are used as the arguments in calls to the member function open. Notice the declaration of the string variables. You must include a number in square brackets after each string variable name, as we did in Display 6.4.

### Warning!

String variables are not ordinary variables and cannot be used in all the ways you can use ordinary variables. In particular, you cannot use an assignment statement to change the value of a string variable.

## 6.2 TOOLS FOR STREAM I/O

> You shall see them on a beautiful quarto page, where a neat rivulet of text shall meander through a meadow of margin.
> RICHARD BRINSLEY SHERIDAN, The School for Scandal

## Formatting Output with Stream Functions

The layout of a program's output is called the format of the output. In C++ you can control the format with commands that determine such details as the number of spaces between items and the number of digits after the decimal point. You already used three output formatting instructions when you learned the formula for outputting dollar amounts of money in the usual way (not in

## DISPLAY 6.4 Inputting a File Name (Optional) (part 1 of 2)

```
//Reads three numbers from the file specified by the user, sums the numbers,
//and writes the sum to another file specified by the user.
#include <fstream>
#include <iostream>
#include <cstdlib>

int main( )
{
    using namespace std;
    char in_file_name[16], out_file_name[16];
    ifstream in_stream;
    ofstream out_stream;

    cout << "I will sum three numbers taken from an input\\n"
         << "file and write the sum to an output file.\\n";
    cout << "Enter the input file name (maximum of 15 characters):\\n";
    cin >> in_file_name;
    cout << "Enter the output file name (maximum of 15 characters):\\n";
    cin >> out_file_name;

    cout << "I will read numbers from the file "
         << in_file_name << " and\\n"
         << "place the sum in the file "
         << out_file_name << endl;

    in_stream.open(in_file_name);
    if (in_stream.fail( ))
    {
        cout << "Input file opening failed.\\n";
        exit(1);
    }

    out_stream.open(out_file_name);
    if (out_stream.fail( ))
    {
        cout << "Output file opening failed.\\n";
        exit(1);
    }

    int first, second, third;
    in_stream >> first >> second >> third;
    out_stream << "The sum of the first 3\\n"
               << "numbers in " << in_file_name << endl
               << "is " << (first + second + third)
               << endl;
    in_stream.close( );
}
```

## DISPLAY 6.4 Inputting a File Name (Optional) (part 2 of 2)

```
out_stream.close();
cout << "End of Program.\n";
return 0;
}
```

| numbers.dat |
|---|
| (Not changed by program.) |
| 1 |
| 2 |
| 3 |
| 4 |

| sum.dat |
|---|
| (After the program is run.) |
| The sum of the first 3 |
| numbers in numbers.dat |
| is 6 |

## Sample Dialogue

> I will sum three numbers taken from an input
> file and write the sum to an output file.
> Enter the input file name (maximum of 15 characters):
> numbers.dat
> Enter the output file name (maximum of 15 characters):
> sum.dat
> I will read numbers from the file numbers.dat and
> place the sum in the file sum.dat
> End of Program.

e-notation) with two digits after the decimal point. Before outputting amounts of money, you inserted the following “magic formula” into your program:

```
cout.setf(ios::fixed);
cout.setf(ios::showpoint);
cout.precision(2);
```

Now that you’ve learned about object notation for streams, we can explain this magic formula and a few other formatting commands.

The first thing to note is that you can use these formatting commands on any output stream. If your program is sending output to a file that is connected to an output stream called out_stream, you can use these same commands to ensure that numbers with a decimal point will be written in the way we normally write amounts of money. Just insert the following in your program:

```
out_stream.setf(ios::fixed);
```
