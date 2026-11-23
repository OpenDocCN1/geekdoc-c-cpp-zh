
In order to get the computer to treat the value returned by toupper or tolower as a value of type char (as opposed to a value of type int), you need to indicate that you want a value of type char. One way to do this is to place the value returned in a variable of type char. The following will output the character 'A', which is usually what we want:

```cpp
char c = toupper('a'); // Places 'A' in the variable c
cout << c;
```

Another way to get the computer to treat the value returned by toupper or tolower as a value of type char is to use a type cast as follows:

```cpp
cout << static_cast<char>(toupper('a'));
```

(Type casts were discussed in Chapter 4 in the section “Type Casting.”)

## SELF-TEST EXERCISES

36. Consider the following code (and assume that it is embedded in a complete and correct program and then run):

```cpp
cout << "Enter a line of input:\n";
char next;
do
{
    cin.get(next);
    cout << next;
} while ( (! isdigit(next)) && (next != '\n') );
cout << "\nEND OF OUTPUT";
```

If the dialogue begins as follows, what will be the next line of output?

Enter a line of input:
I'll see you at 10:30 AM.

37. Write some C++ code that will read a line of text and echo the line with all uppercase letters deleted.

## CHAPTER SUMMARY

- A stream of type ifstream can be connected to a file with a call to the member function open. Your program can then take input from that file.

- A stream of type ofstream can be connected to a file with a call to the member function open. Your program can then send output to that file.

- You should use the member function fail to check whether a call to open was successful.

- An object is a variable that has functions associated with it. These functions are called member functions. A class is a type whose variables are objects. A stream is an example of an object. The types ifstream and ofstream are examples of classes.

- The following is the syntax you use when you write a call to a member function of an object:
  Calling_Object.Member_Function_Name(Argument_List);
  An example with the stream cout as the calling object and precision as the member function is the following:
  cout.precision(2);

- Stream member functions, such as width, setf, and precision, can be used to format output. These output functions work the same for the stream cout, which is connected to the screen, and for output streams connected to files.

- Every input stream has a member function named get that can be used to read one character of input. The member function get does not skip over whitespace. Every output stream also has a member function named put that can be used to write one character to the output stream.

- The member function eof can be used to test for when a program has reached the end of an input file. The member function eof works well for text processing. However, when processing numeric data, you might prefer to test for the end of a file by using the other method we discussed in this chapter.

- A function may have formal parameters of a stream type, but they must be call-by-reference parameters; they cannot be call-by-value parameters. The type ifstream can be used for an input-file stream, and the type ofstream can be used for an output-file stream. (See the next summary point for other type possibilities.)

- If you use istream (spelled without the f) as the type for an input-stream parameter, then the argument corresponding to that formal parameter can be either the stream cin or an input-file stream of type ifstream (spelled with the f). If you use ostream (spelled without the f) as the type for an output stream parameter, then the argument corresponding to that formal parameter can be either the stream cout or an output-file stream of type ofstream (spelled with the f).

## Answers to Self-Test Exercises

- 1. The streams fin and fout are declared as follows:
  ifstream fin;
  ofstream fout;

  The include directive that goes at the top of your file is

  #include <fstream>

  Your code also needs the following:

  using namespace std;

- 2. fin.open("stuff1.dat");
  if (fin.fail())
  {
      cout << "Input file opening failed.\n";
      exit(1);
  }
  fout.open("stuff2.dat");
  if (fout.fail())
  {
      cout << "Output file opening failed.\n";
      exit(1);
  }

- 3. fin.close();
  fout.close();

- 4. You need to replace the stream out_stream with the stream cout. Note that you do not need to declare cout, you do not need to call open with cout, and you do not need to close cout.

- 5. #include <cstdlib>
  Your code also needs the following:
  using namespace std;

- 6. The exit(1) function returns the argument to the operating system. By convention, the operating system uses a 1 as an indication of error status and 0 as an indication of success. What is actually done is system-dependent.

- 7. bla.dobedo(7);

- 8. Both files and program variables store values and can have values retrieved from them. Program variables exist only while the program runs, whereas files may exist before a program is run and may continue to exist after a program stops. In short, files may be permanent; variables are not. Files provide the ability to store large quantities of data, whereas program variables do not provide quite so large a store.

- 9. We have seen the open, close and fail member functions at this point. The following illustrate their use.

```cpp
int c;
ifstream in;
ofstream out;
in.open("in.dat");
if (in.fail() )
{
    cout << "Input file opening failed.\n";
    exit(1);
}
in >> c;
out.open("out.dat");
if (out.fail() )
{
    cout << "Output file opening failed.\n";
    exit(1);
}
out << c;
out.close ( );
in.close ( );
```

- 10. This is the “starting over” text describes at the beginning of this chapter. The file must be closed and opened again. This action puts the read position at the start of the file, ready to be read again.

- 11. The two names are the external file name and the stream name. The external file name is the one used by the operating system. It is the real name of the file, but it is used only in the call to the function open, which connects the file to a stream. The stream name is a stream variable (typically of type ifstream or ofstream). After the call to open, your program always uses the stream name as the name of the file.

- 12. 
  ```
  * 123*123*
  * 123*123*
  ```
  
  Each of the spaces contains exactly two blank characters. Notice that a call to width or call to setw only lasts for one output item.

- 13. 
  ```
  * 123*123 * 123*
  ```
  
  Each of the spaces consists of exactly two blank characters.

- 14. 
  ```
  * 123*123*
  * +123*+123*
  *123 *123 *
  ```
  
  There is just one space between the * and the + on the second line. Each of the other spaces contains exactly two blank characters.

- 15. The output to the file stuff.dat will be exactly the same as the output given in the answer to Exercise 14.

- 16. *12345*
  Notice that the entire integer is output even though this requires more space than was specified by setw.

- 17. a. ios::fixed. Setting this flag causes floating-point numbers not to be displayed in e-notation, that is, not in scientific notation. Setting this flag unsets ios::scientific.

  b. ios::scientific. Setting this flag causes floating-point numbers to be displayed in e-notation, that is, in scientific notation. Setting this flag unsets ios::fixed.

  c. ios::showpoint. Setting this flag causes the decimal point and trailing zeros to be always displayed.

  d. ios::showpos. Setting this flag causes a plus sign to be output before positive integer values.

  e. ios::right. Setting this flag causes subsequent output to be placed at the right end of any field that is set with the width member function. That is, any extra blanks are put before the output. Setting this flag unsets ios::left.

  f. ios::left. Setting this flag causes subsequent output to be placed at the left end of any field that is set with the width member function. That is, any extra blanks are put after the output. Setting this flag unsets ios::right.

- 18. You need to replace outstream with cout and delete the open and close calls for outstream. You do not need to declare cout, open cout, or close cout. The #include <fstream> directive has all the iostream members you need for screen I/O, though it does no harm, and may make the program clearer, to #include <iostream>.

```cpp
1
2
3
```

```cpp
void to_screen(ifstream& file_stream)
{
    int next;
    while (file_stream >> next)
        cout << next << endl;
}
