
Display 6.2 contains the program from Display 6.1 rewritten to include tests to see if the input and output files were opened successfully. It processes files in exactly the same way as the program in Display 6.1. In particular, assuming that the file infile.dat exists and has the contents shown in Display 6.1, the program in Display 6.2 will create the file outfile.dat that is shown in Display 6.1. However, if there were something wrong and one of the calls to open failed, then the program in Display 6.2 would end and send an appropriate error message to the screen. For example, if there were no file named infile.dat, then the call to in_stream.open would fail, the program would end, and an error message would be written to the screen.

Notice that we used cout to output the error message; this is because we want the error message to go to the screen, as opposed to going to a file. Since this program uses cout to output to the screen (as well as doing file I/O), we have added an include directive for the header file iostream. (Actually, your program does not need to have #include <iostream> when the program has #include <fstream>, but it causes no problems to include it, and it reminds you that the program is using screen output in addition to file I/O.)

## Techniques for File I/O

As we already noted, the operators >> and << work the same for streams connected to files as they do for cin and cout. However, the programming style for file I/O is different from that for I/O using the screen and keyboard. When reading input from the keyboard, you should prompt for input and echo the input, like this:

```
cout << "Enter the number: ";
cin >> the_number;
cout << "The number you entered is " << the_number;
```

When your program takes its input from a file, you should not include such prompt lines or echoing of input, because there is nobody there to read and respond to the prompt and echo. When reading input from a file, you must be certain the data in the file is exactly the kind of data that the program expects. Your program then simply reads the input file assuming that the data it needs will be there when it is requested. If in_file is a stream variable that is connected to an input file and you wish to replace the previous keyboard/screen I/O shown with input from the file connected to in_file, then you would replace those three lines with the following line:

```
in_file >> the_number;
```

You may have any number of streams opened for input or output. Thus, a single program can take input from the keyboard and also take input from one or more files. The same program could send output to the screen and to one or more files. Alternatively, a program could take all of its input from the keyboard and send output to both the screen and a file. Any combination of input and output streams is allowed. Most of the examples in this book will use cin and cout to do I/O using the keyboard and screen, but it is easy to modify these programs so that the program takes its input from a file and/or sends its output to a file.

## DISPLAY 6.2 File I/O with Checks on open

```
1 //Reads three numbers from the file infile.dat, sums the numbers,
2 //and writes the sum to the file outfile.dat.
3 #include <fstream>
4 #include <iostream>
5 #include <cstdlib>
6 using namespace std;
7 {
8 using namespace std;
9 ifstream in_stream;
10 ofstream out_stream;
11 in_stream.open("infile.dat");
12 if (in_stream.fail())
13 {
14 cout << "Input file opening failed.\n";
15 exit(1);
16 }
17 out_stream.open("outfile.dat");
18 if (out_stream.fail())
19 {
20 cout << "Output file opening failed.\n";
21 exit(1);
22 }
23 int first, second, third;
24 in_stream >> first >> second >> third;
25 out_stream << "The sum of the first 3\n"
26 << "numbers in infile.dat\n"
27 << "is " << (first + second + third)
28 << endl;
29 in_stream.close();
30 out_stream.close();
31 return 0;
32 }
```

### Screen Output (if the file infile.dat does not exist)

```
Input file opening failed.
```

## Summary of File I/O Statements

In this sample the input comes from a file with the directory name infile.dat, and the output goes to a file with the directory name outfile.dat.

- Place the following #include directives in your program file:
  
  ```
  #include <fstream>  <-- For file I/O
  #include <iostream> <-- For cout
  #include <cstdlib>  <-- For exit
  ```

- Choose a stream name for the input stream (for example, in_stream), and declare it to be a variable of type ifstream. Choose a stream name for the output file (for example, out_stream), and declare it to be of type ofstream:
  
  ```
  using namespace std;
  ifstream in_stream;
  ofstream out_stream;
  ```

- Connect each stream to a file using the member function open with the external file name as an argument. Remember to use the member function fail to test that the call to open was successful:
  
  ```
  in_stream.open("infile.dat");
  if (in_stream.fail())
  {
      cout << "Input file opening failed.\n";
      exit(1);
  }
  out_stream.open("outfile.dat");
  if (out_stream.fail())
  {
      cout << "Output file opening failed.\n";
      exit(1);
  }
  ```

- Use the stream in_stream to get input from the file infile.dat just like you use cin to get input from the keyboard. For example:
  
  ```
  in_stream >> some_variable >> some_other_variable;
  ```

- Use the stream out_stream to send output to the file outfile.dat just like you use cout to send output to the screen. For example:
  
  ```
  out_stream << "some_variable = "
           << some_variable << endl;
  ```

- Close the streams using the function close:
  
  ```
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

- 7. Suppose b1a is an object, dobledo is a member function of the object b1a, and dobledo takes one argument of type int. How do you write a call to the member function dobledo of the object b1a using the argument 7?

- 8. What characteristics of files do ordinary variables share? What characteristics of files are different from ordinary variables in a program?

- 9. Name at least three member functions associated with an istream object, and give examples of usage of each.

- 10. A program has read half of the lines in a file. What must the program do to the file to enable reading the first line a second time?

- 11. In the text it says “a file has two names.” What are the two names? When is each name used?

## Appending to a File (Optional)

When sending output to a file, your code must first use the member function open to open a file and connect it to a stream of type ofstream. The way we have done thus far (with a single argument for the file name) always gives an empty file. If a file with the specified name already exists, its old contents are lost. There is an alternative way to open a file so that the output from your program will be appended to the file after any data already in the file.

To append your output to a file named important.txt, you would use a two-argument version of open, as illustrated by the following:

```
ofstream outStream;
outStream.open("important.txt", ios::app);
```

If the file important.txt does not exist, this will create an empty file with that name to receive your program's output, but if the file already exists, then all the output from your program will be appended to the end of the file so that old data in the file is not lost. This is illustrated in Display 6.3.

## DISPLAY 6.3 Appending to a File (Optional) (part 1 of 2)

```
1 //Appends data to the end of the file data.txt.
2 #include <fstream>
3 #include <iostream>
4 
5 int main( )
6 {
7     using namespace std;

9     cout << "Opening data.txt for appending.\n";
10   ofstream fout;
11   fout.open("data.txt", ios::app);
12   if (fout.fail( ))
13   {
14       cout << "Input file opening failed.\n";
15       exit(1);
16   }

18   fout << "5 6 pick up sticks.\n"
19        << "7 8 ain't C++ great!\n";

21   fout.close( );
22   cout << "End of appending to file.\n";

24   return 0;
25 }
```
