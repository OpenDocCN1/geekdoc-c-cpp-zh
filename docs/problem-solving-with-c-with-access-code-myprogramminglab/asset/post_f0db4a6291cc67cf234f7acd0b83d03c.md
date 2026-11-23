
27. Suppose that the program described in Self-Test Exercise 26 is run and the dialogue begins as follows (instead of beginning as shown in Self-Test Exercise 26). What will be the next line of output?

```
Enter a line of input:
0 1 2 3 4 5 6 7 8 9 10 11
```

28. Consider the following code (and assume that it is embedded in a complete and correct program and then run):

```
char next;
int count = 0;
cout << "Enter a line of input:\n";
cin >> next;
while (next != '\n')
{
    if ((count % 2) == 0)
        cout << next;
    count++;
    cin >> next;
}
```

If the dialogue begins as follows, what will be the next line of output?

```
Enter a line of input:
0 1 2 3 4 5 6 7 8 9 10 11
```

29. Define a function called copy_char that takes one argument that is an input stream. When called, copy_char will read one character of input from the input stream given as its argument and will write that character to the screen. You should be able to call your function using either cin or an input-file stream as the argument to your function copy_char. (If the argument is an input-file stream, then the stream is connected to a file before the function is called, so copy_char will not open or close any files.) For example, the first of the following two calls to copy_char will copy a character from the file stuff.dat to the screen, and the second will copy a character from the keyboard to the screen:

```
ifstream fin;
fin.open("stuff.dat");
copy_char(fin);
copy_char(cin);
```

30. Define a function called copy_line that takes one argument that is an input stream. When called, copy_line reads one line of input from the input stream given as its argument and writes that line to the screen. You should be able to call your function using either cin or an input-file stream as the argument to your function copy_line. (If the argument is an input-file stream, then the stream is connected to a file before the function is called, so copy_line will not open or close any files). For example, the first of the following two calls to copy_line will copy a line from the file stuff.dat to the screen, and the second will copy a line from the keyboard to the screen:

```
ifstream fin;
fin.open("stuff.dat");
copy_line(fin);
copy_line(cin);
```

31. Define a function called send_line that takes one argument that is an output stream. When called, send_line reads one line of input from the keyboard and outputs the line to the output stream given as its argument. You should be able to call your function using either cout or an output-file stream as the argument to your function send_line. (If the argument is an output-file stream, then the stream is connected to a file before the function is called, so send_line will not open or close any files.) For example, the first of the following calls to send_line copies a line from the keyboard to the file morestuff.dat, and the second copies a line from the keyboard to the screen:

```
ofstream fout;
fout.open("morestuff.dat");
cout << "Enter 2 lines of input:\n";
send_line(fout);
send_line(cout);
```

32. (This exercise is for those who have studied the optional section on default arguments.) What output does the following function provide in response to the following calls?

```
void func(double x, double y = 1.1, double z = 2.3)
{
    cout << x << " " << y << " " << z << endl;
}
```

- Calls:
- a. func(2.0);
- b. func(2.0, 3.0);
- c. func(2.0, 3.0, 4.0);

33. (This exercise is for those who have studied the optional section on default arguments.) Write several functions that overload the function name to get the same effect as all the calls in the default function arguments in the previous Self-Test Exercise.

## The eof Member Function

Every input-file stream has a member function called eof that can be used to determine when all of the file has been read and there is no more input left for the program. This is the second technique we have presented for determining when a program has read everything in a file.

The letters eof stand for _end of file_, and eof is normally pronounced by saying the three letters e-o-f. The function eof takes no arguments, so if the input stream is called fin, then a call to the function eof is written

```
fin.eof()
```

This is a Boolean expression that can be used to control a while loop, a do-while loop, or an if-else statement. This expression is satisfied (that is, is true), if the program has read past the end of the input file; otherwise, the expression above is not satisfied (that is, is false).

eof is usually used with "not"

Since we usually want to test that we are not at the end of a file, a call to the member function eof is typically used with a not in front of it. Recall that in C++ the symbol ! is used to express not. For example, consider the following statement:

```
if (! fin.eof())
    cout << "Not done yet.";
else
    cout << "End of the file.";
```

The Boolean expression after the if means “not at the end of the file connected to fin.” Thus, the if-else statement above will output the following to the screen:

Not done yet.

provided the program has not yet read past the end of the file that is connected to the stream fin. The if-else statement will output the following, if the program has read beyond the end of the file:

End of the file.

As another example of using the eof member function, suppose that the input stream in_stream has been connected to an input file with a call to open. Then the entire contents of the file can be written to the screen with the following while loop:

Ending an input loop with the eof function

```
in_stream.get(next);
while (! in_stream.eof())
{
    cout << next;
    in_stream.get(next);
}
```

If you prefer, you can use cout.put(next) here.

This while loop reads each character from the input file into the char variable next using the member function get, and then writes the character to the screen. After the program has passed the end of the file, the value of in_stream.eof() changes from false to true. So,

```
(! in_stream.eof())
```

changes from true to false and the loop ends.

Notice that in_stream.eof() does not become true until the program attempts to read a character beyond the end of the file. For example, suppose the file contains the following (without any new-line after the c):

```
ab
c
```

This is actually the following list of four characters:

```
ab<the new-line character '\n'>c
```

This loop reads an 'a' and writes it to the screen, then reads a 'b' and writes it to the screen, and then reads the new-line character '\n' and writes it to the screen, and then reads a 'c' and writes it to the screen. At that point the loop will have read all the characters in the file. However, in_stream.eof() will still be false. The value of in_stream.eof() will not change from false to true until the program tries to read one more character. That is why the while loop ends with in_stream.get(next). The loop needs to read one extra character in order to end the loop.

There is a special end-of-file marker at the end of a file. The member function eof does not change from false to true until this end-of-file marker is read. That's why the example while loop could read one character beyond what you think of as the last character in the file. However, this end-of-file marker is not an ordinary character and should not be manipulated like an ordinary character. You can read this end-of-file marker but you should not write it out again. If you write out the end-of-file marker, the result is unpredictable. The system automatically places this end-of-file marker at the end of each file for you.

The next Programming Example uses the eof member function to determine when the program has read the entire input file.

## Deciding how to test for the end of an input file

You now have two methods for detecting the end of a file. You can use the eof member function or you can use the method we described in the Programming Tip entitled “Checking for the End of a File.” In most situations you can use either method, but many programmers use the two different methods in different situations. If you do not have any other reason to prefer one of these two methods, then use the following general rule: Use the eof member function when you are treating the input as text and reading the input with the get member function; use the other method when you are processing numeric data.
