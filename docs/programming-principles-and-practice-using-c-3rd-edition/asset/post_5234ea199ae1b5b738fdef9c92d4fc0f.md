
This prints:
precision: 1234.56789 - 1234.57 - 1234.567890000000034 -

You can combine formatting directives. For example:
cout << format("{:12} - {:12.8} - {:30.20e} - '\n', d, d, d);

### TRY THIS
See what that last statement prints, and explain it. Try some other formats.

## 9.11 String streams

You can use a string as the source of an istream or the target for an ostream. An istream that reads from a string is called an istringstream and an ostream that stores characters written to it in a string is called an ostringstream. For example, an istringstream is useful for extracting values from a formatted string:

```cpp
Point get_coordinates(const string& s) // extract {x,y} from "(x,y)"
{
    istringstream is{s}; // make a stream so that we can read from s
    Point xy;
    char left_paren, ch, right_paren;
    is >> left_paren >> xy.x >> ch >> xy.y >> right_paren;
    if (!is || left_paren != '(' || ch != ',' || right_paren != ')')
        error("format error: ",s);
    return xy;
}
```

```cpp
// testing:
auto c1 = get_coordinates("2.3");
auto c2 = get_coordinates(" 200, 300 ");
auto c3 = get_coordinates("100,400"); // will call error()
```

If we try to read beyond the end of an istream's string, the istream will go into eof() state. This means that we can use “the usual input loop” for an istringstream; an istringstream really is a kind of istream.

The stringstreams are generally used when we want to separate actual I/O from processing. For example, a string argument for get_coordinates() will usually originate from a file (e.g., a Web log), a GUI library, or a keyboard. Similarly, the message we composed in my_code() will eventually end up written to an area of a screen.

A simple use of an ostringstream is to construct strings by concatenation. For example:

```cpp
int seq_no = get_next_number(); // get the number of a log file
ostringstream name;
name << "myfile" << seq_no << ".log"; // e.g., myfile17.log
ofstream logfile(name.str()); // e.g., open myfile17.log
```

For logfiles, people often want fixed-length file names. In such cases, we can pad the names with the appropriate number of leading zeros:

```cpp
name << "myfile" << setw(6) << setfill('0') << seq_no << ".log"; // i.e., myfile000017.log
```

Yes, external constraints can make I/O messy.

Usually, we initialize an istream with a string and then read the characters from that string using input operations. Conversely, we typically initialize an ostringstream to the empty string and then fill it using output operations.

## Drill

- [1] Start a program called Test_Output.cpp. Declare an integer birth_year and assign it the year you were born.

- [2] Output your birth_year in decimal, hexadecimal, and octal form.

- [3] Label each value with the name of the base used.

- [4] Did you line up your output in columns using the tab character? If not, do it.

- [5] Now output your age.

- [6] Was there a problem? What happened? Fix your output to decimal.

- [7] Go back to 2 and cause your output to show the base for each output.

- [8] Try reading as octal, hexadecimal, etc.:
  ```cpp
  cin >> a >> oct >> b >> hex >> c >> d;
  cout << a << "\t" << b << "\t" << c << "\t" << d << "\n";
  ```
  Run this code with the input
  ```
  1234 1234 1234 1234
  ```
  Explain the results.

- [9] Write some code to print the number 1234567.89 three times, first using defaultfloat, then fixed, then scientific forms. Which output form presents the user with the most accurate representation? Explain why?

- [10] Make a simple table including last name, first name, telephone number, and email address for yourself and at least five of your friends. Use strings to hold all values, even for the phone numbers. Experiment with different field widths until you are satisfied that the table is well presented.

- [11] Defining a data type Point that has two coordinate members x and y. Define << and >> for Point as discussed in §9.3.1.

- [12] Using the code and discussion in §9.3.1, prompt the user to input seven (x,y) pairs. As the data is entered, store it in a vector<Point> called original_points.

- [13] Print the data in original_points to see what it looks like.

- [14] Open an ofstream and output each point to a file named mydata.txt. We suggest the .txt suffix to make it easier to look at the data with an ordinary text editor if you are using Windows.

- [15] Open an ifstream for mydata.txt. Read the data from mydata.txt and store it in a new vector called processed_points.

- [16] Print the data elements from both vectors.
- [17] Compare the two vectors and print "Something's wrong!" if the number of elements or the values of elements differ.

## Review

- [1] Why is I/O tricky for a programmer?
- [2] What does the notation << hex do?
- [3] What are hexadecimal numbers used for in computer science? Why?
- [4] Name some of the options you may want to implement for formatting integer output.
- [5] What is a manipulator?
- [6] What is the default output format for floating-point values?
- [7] Explain what setprecision() and setw() do.
- [8] Which of the following manipulators do not "stick": hex, scientific, setprecision(), setw()?
- [9] In format(), how do you specify where an argument is placed on output?
- [10] Give two examples where a stringstream can be useful.
- [11] When would you prefer line-oriented input to type-specific input?
- [12] What does isalnum(c) do?
- [13] When dealing with input and output, how is the variety of devices dealt with in most modern computers?
- [14] What, fundamentally, does an istream do?
- [15] What, fundamentally, does an ostream do?
- [16] What, fundamentally, is a file?
- [17] What is a file format?
- [18] Name four different types of devices that can require I/O for a program.
- [19] What are the four steps for reading a file?
- [20] What are the four steps for writing a file?
- [21] Name and define the four stream states.
- [22] Discuss how the following input problems can be resolved:
  a. The user typing an out-of-range value
  b. Getting no value (end-of-file)
  c. The user typing something of the wrong type
- [23] In what way is input usually harder than output?
- [24] In what way is output usually harder than input?
- [25] Why do we (often) want to separate input and output from computation?
- [26] What are the two most common uses of the istream member function clear()?
- [27] What are the usual function declarations for << and >> for a user-defined type X?
- [28] How do you specify where an argument is inserted into a format string in format()?
- [29] What is the notation for bases of decimal values in format()?
- [30] How do you specify the precision of floating-point values in format()?

## Terms

| binary | hexadecimal | octal | getline() |
|---|---|---|---|
| character classification | output formatting | decimal | line-oriented input |
| defaultfloat | manipulator | scientific | get() |
| setprecision() | fixed | << | >> |
| bad() | good() | ostream | buffer |
| ifstream | output device | clear() | input device |
| output operator | close() | input operator | stream state |
| device driver | iostream | structured file | eof() |
| istream | terminator | fail() | ofstream |
| unget() | file | open() | format() |
| tolower() | setw() | setfill() | isdigit() |
| isalpha() | | | |

## Exercises

- [1] Write a program that reads a text file and converts its input to all lowercase, producing a new file.

- [2] Write a program that given a file name and a word will output each line that contains that word together with the line number. Hint: getline().

- [3] Write a program that removes all vowels from a file ("disemvowels"). For example, Once upon a time! becomes nc pn tm!. Surprisingly often, the result is still readable; try it on your friends.

- [4] Write a program called multi_input.cpp that prompts the user to enter several integers in any combination of octal, decimal, or hexadecimal, using the 0 and 0x base prefixes; interprets the numbers correctly; and converts them to decimal form. Then your program should output the values in properly spaced columns like:
  ```
  0x43 hexadecimal converts to 67 decimal
  0123 octal converts to 83 decimal
  65 decimal converts to 65 decimal
  ```

- [5] Write a program that reads strings and for each string outputs the character classification of each character, as defined by the character classification functions presented in §9.10.3. Note that a character can have several classifications (e.g., x is both a letter and an alphanumeric).

- [6] Write a program that replaces punctuation with whitespace. Consider . (dot) ; (semicolon) , (comma), ? (question mark), - (dash), ' (single quote) punctuation characters. Doesn't modify characters in a pair of double quotes "". For example, -- don't use the as-if rule. becomes -- don t use the as if rule .

- [7] Modify the program from the previous exercise so that it replaces don't with do not, can't with cannot, etc.; leaves hyphens within words intact (so that we get -- do not use the as-if rule ); and converts all characters to lowercase.

- [8] Use the program from the previous exercise to make a sorted list of words. Run the result on a multi-page text file, look at the result, and see if you can improve the program to make a
