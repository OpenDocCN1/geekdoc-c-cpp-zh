all the modules together. Testing modules separately is less work than trying to test an entire program. In a smaller section of code, it’s less likely that multiple errors will combine to produce behavior that is difficult to analyze.

# Testing and Debugging Hints

+   1. Input and output statements always begin with the name of a stream object, and the >> and << operators point in the direction in which the data is going. The statement cout << n;
+   sends data to the output stream cout, and the statement
+   cin >> n;
+   sends data to the variable n.
+   
+   2. When a program takes input from or sends output to a file, each I/O statement from or to the file should use the name of the file stream, not cin or cout.
+   
+   3. The **open** function associated with an **ifstream** or **ofstream** object requires a C string as an argument. The argument cannot be a **string** object. At this point in the book, the argument can only be (a) a literal string or (b) the C string returned by the function call **myString.c_str()**, where **myString** is of type **string**.
+   
+   4. When you open a data file for input, make sure that the argument to the open function supplies the correct name of the file.
+   
+   5. When reading a character string into a **string** object, the >> operator stops at, but does not consume, the first trailing whitespace character.
+   
+   6. Each input statement must specify the correct number of variables, and each of those variables must be of the correct data type.
+   
+   7. If your input data is mixed (character and numeric values), be sure to deal with intervening blanks.
+   
+   8. Echo print the input data to verify that each value is where it belongs and is in the proper format. (This is crucial, because an input failure in C++ doesn’t produce an error message or terminate the program.)

# Summary

Programs operate on data. If data and programs are kept separate, the data is available to use with other programs, and the same program can be run with different sets of input data.

The extraction operator (>>) inputs data from the keyboard or a file, storing