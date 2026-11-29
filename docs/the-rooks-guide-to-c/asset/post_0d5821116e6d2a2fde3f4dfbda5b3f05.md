
```cpp
#include <iostream> // For cin and cout
#include <fstream> // For ifstream and ofstream
using namespace std;
int main ()
{
    //Declares a variable of type ifstream called inFile
    ifstream inFile;
    //Declares a variable of type ofstream called outFile
    ofstream outFile;

    //Opens text file for input
    inFile.open("TextFile.txt");
    //Creates text file for output
    outFile.open("OutputTextFile.txt");

    return 0;
}
```

Once you are done with the file, it is good practice to close it. Closing the file disconnects it from the program and prevents the program from continuing to read from or write to the file. If the program ends normally or crashes, the files will be automatically closed. Closing files is even simpler than opening them. All you need to do is use the close function with empty parentheses. For example, to close both inFile and outFile:

```cpp
inFile.close();
outFile.close();
```

## 18.4 Reading from a File

We use the ifstream class to read data from a file. Instead of having a user input data from the keyboard, we now input the data from a file. As you recall from earlier in the book, we used cin with >>, the extraction operator. This is the operator we use when we would like get input from the keyboard and it is also used with ifstream objects. Once we have declared our variable of type ifstream and opened a file, we can use it to input data. Using this is very similar to cin except we replace `cin` with the name of our variable. For example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    int number = 5;
    ifstream inFile;

    inFile.open("TextFile.txt");

    inFile >> number;
    // The value 5 in number is overwritten
    // by the integer stored in the file

    return 0;
}
```

This will read in one integer from the file and store it into the variable `number`. You can input all different types of data including characters, doubles, and floats. Overall, `ifstream` objects are very similar to `cin`--you just have to declare one and remember to use the variable name instead of `cin`.

### 18.5 Writing data to a File

We use the `ofstream` class to output data to files. `cout` outputs data to our screen whereas `ofstream` stores data in files. Just like `cout`, `ofstream` objects use `<<`, the **insertion operator**. Using this is very similar to `cout` except we replace the cout with the name of our variable. For example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
    char letter = 'A';
    ofstream outfile;
    outfile.open("OutputTextFile.txt");
    outfile << letter; // Puts the letter 'A' into the file
    outfile.close();
    return 0;
}
```

This example would write the letter 'A' to the text file we created named OutputTextFile.txt. You can also create numeric variables and output them to the file just like:

```cpp
int num = 10;
outFile << num << endl;
```

This example would output the number 10 and create a new line in the text file we created.

## 18.6 Introduction to Classes and Objects

We will go into more detail about classes and objects in Chapter 21 but it is necessary to go over it briefly in this section. Both cin and cout are objects. An object is a variable that has functions built in and may have multiple pieces of data associated with it. ifstream and ofstream are object types that define which operations may be performed on and which data are stored in the objects. For example, the function open() (along with close() and many others) is considered a member function of ifstream and ofstream, which means it is a function that is associated with object of those two types. Getting a little more into detail, these object types are defined as part of a class. A class is a blueprint for complex data types. We already know data types such as integers, doubles, and chars, but when classes, you will be able to design your own data type. When calling the functions open or close, you will notice we use a period between the object name and the function. We call this the dot operator and it is used to reference member functions and member variables of a class.

## 18.7 Other functions

The `<fstream>` library comes with many functions to help test to see if things are working. One example is the `fail()` function. We use this function to determine whether the file was opened successfully or not. We usually use `if` statements with the function so that if the file does not open correctly we can warn the user. For example:

```cpp
inFile.open("TextFile.txt");
if (inFile.fail())
{
    cout << "Failed to open!";
}
```

This will warn the user if the file did not open correctly. If the file did open correctly, the program would continue without printing the error message.

The next function is the `eof()` (end of file) function. This function tests to see if the stream has reached the end of the file. This function is very useful in order to know when to stop reading from the file. For example:

```cpp
int number;
inFile.open("TextFile.txt");
while (!inFile.eof())
{
    inFile >> number;
}
```

This example shows how the `eof()` function can be used in a `while` loop. The `while` loop will read integers from the file until the program reaches the end of the file. This is useful for gathering all the data from one file.

The `get()` and `put()` functions are used to read and write single characters, respectively. The function `get()` allows the program to read in a single character into a variable of type `char`. When we use the `>>` operator, spaces, tabs and newlines—the whitespace characters—around data are skipped automatically. However with `get()`, nothing is done automatically, so the whitespace characters can be extracted, too. The member function `get()` takes one argument in parentheses that must be a `char` variable. For example:

```cpp
char Character;
ifstream inFile;

cin.get(Character);
//or
inFile.get(Character);
```

This will read in the next character typed on the keyboard or from the file. Even if the next character is a space, tab, or newline, the program will store that character in the variable. The put() function is used to output one character. This function takes one argument of type char in the parentheses. For example:

```cpp
char Character = '\n'; // newline character
ofstream outFile;

cout.put(Character);
// or
outFile.put(Character);
```

## 18.8 Review Questions

- 1. What do we call the type of object used to control data flowing into your program?
- 2. What do we call the type of object used to control data flowing out of your program?
- 3. What header file must you #include in order to use ifstream and ofstream?
- 4. What are ifstream and ofstream used for?
- 5. How do you declare an ifstream object named input and an ofstream object named output?
- 6. How would you open a file named TextFile.txt with an ifstream object called input?
- 7. How would you close a file named TextFile.txt with an ofstream object called output?
- 8. What kind of function is the eof() function and what does it do?
- 9. What are the benefits of using files for input and output?
- 10. What is the difference between cin >> c; and cin.get(c); if c is of type char?
- 11. Write a program that outputs the contents of some file to the screen.
- 12. Write a program that reads in a text file and prints to the screen the number of times the character 'e' shows up.

## 18.9 Review Answers

- 1. An input stream
- 2. An output stream
- 3. You need to `#include <fstream>`
- 4. `ifstream` is used to read data from a file. `ofstream` is used to write data to a file.
- 5. `ifstream input;`
  `ofstream output;`
- 6. `input.open("TextFile.txt");`
- 7. `output.close();`
- 8. The `eof()` function is a member function. It returns `true` if the program has reached the end of the file.
- 9. File input and output are useful because files provide a way to store data permanently. With keyboard input and screen output, the data is temporary and disappears once the program is finished. The data stored in files on the other hand remains the same until another program changes it. Also, an input file can be used by many programs at the same time without having to store multiple copies or re-enter the data over and over again.
- 10. The first `cin` statement the next non-whitespace character into c, but the call to `cin.get()` stores the next character in c whether it is whitespace or not.

## 18.10 Further Reading

- http://www.cprogramming.com/tutorial/lesson10.html
- http://www.cplusplus.com/doc/tutorial/files/
- http://www.tutorialspoint.com/cplusplus/cpp_files_streams.htm
