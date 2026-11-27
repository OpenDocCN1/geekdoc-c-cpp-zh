the values have been read.

You already know how easy it is for a program to read data from a file. By placing the statement that reads the data in a loop, the same statement can be executed multiple times and can be used to read any amount of data. For example, it would be easy to modify Program 5-10 to read the sales figures from Program 5-11 to read the game points from a data file, rather than having these points input from the keyboard by the user. But both of these programs require the user to know, before the program is run, how many data values there are. Program 5-10 requires the user to enter the number of data values to be read and Program 5-11 requires the user to input a sentinel value to signal that there is no more data when all the values have been entered.

When reading data from a file, it is not necessary for the user to know how many data values there are or where the data ends. This is because files have an end of file mark at their end. You cannot see it, but it is there and a program can look to see if it has not yet been encountered. One way to do this is with the eof member function, which can be called for any ifstream object. It returns true when the previous read encountered the end of file.

Otherwise it returns false. The format of the function call is

inputfile.eof()

where inputfile is the name of an ifstream object. The following code segment shows a call to this function being used to control a loop.

```
```cpp
inputfile >> item;    // Read a value from the
                        // file.
while (!inputfile.eof())  // While the end of file
{                     // has not been reached,
    cout << item << endl; // Display the value just
    inputfile >> item;    // Read the next value
}
```
```