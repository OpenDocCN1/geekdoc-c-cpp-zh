4.4.4 What are the four things we must do to have a program use file I/O? (p. 153)
4.4.5 Which data type is used for a file input stream? (p. 153)
4.4.6 Which data type is used for a file output stream? (p. 153)
4.4.7 What is wrong with the following code: (p. 160)
string filename = "data.txt";
ifstream inFile;
inFile.open(filename);
4.4.8 What conditions would you look for in a problem to decide whether interactive or noninteractive input is appropriate? (p. 152) 4.4.9 After including the header file fstream and declaring a file stream, what is the next step in using a file I/O? (p. 153)

# 4.5 Input Failure

When a program inputs data from the keyboard or an input file, things can go wrong. Suppose that we’re executing a program. It prompts us to enter an integer value, but we absentmindedly type some letters of the alphabet. The input operation fails because of the invalid data. In C++ terminology, the cin stream has entered the fail state. Once a stream has entered the fail state, any further I/O operations using that stream are considered to be null operations—that is, they have no effect at all. Unfortunately for us, the computer does not halt the program or display any error message. The computer just continues executing the program, silently ignoring each additional attempt to use that stream.

Invalid data is the most common reason for input failure. When your program takes an int value as input, it expects to find only digits in the input stream, possibly preceded by a plus or minus sign. If there is a decimal point somewhere within the digits, does the input operation fail? Not necessarily—it depends on where the reading marker is. Let’s look at an example.

Assume that a program has int variables i, j, and k, whose contents are currently 10, 20, and 30, respectively. The program now executes the following two statements: cin >> i >> j >> k; cout << "i: " << i << " j: " << j << " k: " << k;

If we type these characters for the input data:

1234.56 7 89