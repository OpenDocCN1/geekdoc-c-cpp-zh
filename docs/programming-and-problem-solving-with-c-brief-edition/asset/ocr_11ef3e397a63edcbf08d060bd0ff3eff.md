All of the istream operations you have learned about—the extraction operator (>>), the get function, and the ignore function—are also valid for the fstream type. Likewise, all of the ostream operations, such as the insertion operator (<<) and the endl, setw, and setprecision manipulators, apply to the ofstream type. To these basic operations, the ifstream and ofstream types add some more operations designed specifically for file I/O.

# Declaring File Streams

In a program, you declare stream variables the same way that you declare any variable—you specify the data type and then the variable name:

```
int     someInt;
float   someFloat;
ifstream inFile;
ofstream outFile;
```

(You don't have to declare the stream variables cin and cout. The header file iostream already does so for you.)

For our Mortgage program, let's name the input and output file streams inData and outData. We declare them like this:

```
ifstream inData; // Holds loan amount, interest, and length
ofstream outData; // Holds input values and monthly payments
```

Note that the ifstream type is for input files only, and the ofstream type is for output files only. With these data types, you cannot read from and write to the same file.

# Opening Files

The third thing we have to do is prepare each file for reading or writing, an act called opening a file. Opening a file causes the computer's operating system to perform certain actions that allow us to proceed with file I/O.

In our example, we want to read from the file stream inData and write to the file stream outData. We open the relevant files by using these statements:

```
inData.open("loan.in");
outData.open("loan.out");
```

Both of these statements are function calls (notice the telltale arguments—the mark of a function). In each function call, the argument is a literal string enclosed by quotes. The first statement is a call to a function named open, which is associated with the ifstream data type. The second statement is a call to another function (also named open) associated with the ofstream data type. As we have seen earlier, we use dot notation (as in inData.open) to call certain library functions that are tightly associated with data types.

Exactly what does an open function do? First, it associates a stream variable used in your program with a physical file on disk. Our first function call creates a connection between the stream variable inData and the actual disk file, named loan.in. (Names of file streams must be identifiers; they are variables in your program. But some computer systems do not use this syntax for file names on disk. For example, many systems allow or even require a dot within a file name.) Similarly, the second function call associates the stream variable outData with the disk file loan.out. Associating a program's name for a file (outData) with