+   m) Use istream member function read to input 50 characters into char array line.
+   n) Read 10 characters into character array name. Stop reading characters if the '.' delimiter is encountered. Do not remove the delimiter from the input stream. Write another statement that performs this task and removes the delimiter from the input.
+   o) Use the istream member function gcount to determine the number of characters input into character array line by the last call to istream member function read, and output that number of characters, using ostream member function write.
+   p) Output 124, 18.376, 'Z', 1000000 and "string", separated by spaces.
+   q) Display cout's current precision setting.
+   r) Input an integer value into int variable months and a floating-point value into float variable percentagerate.
+   s) Print 1.92, 1.925 and 1.9258 separated by tabs and with 3 digits of precision, using a stream manipulator.
+   t) Print integer 100 in octal, hexadecimal and decimal, using stream manipulators and separators.
+   u) Print integer 100 in decimal, octal and hexadecimal separated by tabs, using a stream manipulator to change the base.
+   v) Print 1234 right justified in a 10-digit field.
+   w) Read characters into character array line until the character 'z' is encountered, up to a limit of 20 characters (including a terminating null character). Do not extract the delimiter character from the stream.
+   x) Use integer variables x and y to specify the field width and precision used to display the double value 87.4573, and display the value.

# 13.4 (Find and Correct Code Errors) Identify the error in each of the following statements and explain how to correct it.

+   a) cout << "Value of x << y is: " << x << y;
+   b) The following statement will print the integer value of 'c'.
+   cout << 'c';
+   c) cout << "A string in quotes";

# 13.5 (Show Outputs) For each of the following, show the output.

+   a) cout << "12345" << endl;
+   cout.width( 5 );
+   cout.fill( '*' );
+   cout << setw( 10 ) << 123;
+   b) cout << setw( 10 ) << setfill( '*' ) << 10000;
+   c) cout << setw( 8 ) << setprecision( 3 ) << 102.987654;
+   d) cout << showbase << oct << 99 << endl << hex << 99;
+   e) cout << 100000 << endl << showpos << 100000;
+   f) cout << setw( 10 ) << setprecision( 2 ) << scientific << 444.93738;

# Answers to Self-Review Exercises

+   13.1 a) streams. b) left, right and internal. c) flags. d) <ostream>. e) <iomanip>. f) <fstream>. g) write. h) istream. i) cerr or clog. j) ostream. k) <<, cin, cout, cerr and clog. m) >>, oct, hex and dec. o) showpos.

+   13.2 a) False. The stream member function flags with a fmtflags argument sets the flags state to its argument and returns the prior flag settings. b) False. The stream insertion and stream extraction operators are not overloaded for all user-defined types. You must specifically provide the overloaded operator functions to overload the user operators for use with each user-defined type you create. c) False. The stream member function flags with no arguments returns the