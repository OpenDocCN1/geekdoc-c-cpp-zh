
- 4. Set the precision with a call to the `precision()` function, then display an explanation and, in a loop, display the array values a second time.

```cpp
cout.precision(2);
cout << "After precision(2) call" << endl;
for(x = 0; x < ARRAY_SIZE; ++x)
{
    cout.width(FIELD_SIZE);
    cout << values[x] << endl;
}
```

- 5. Use the `fixed` manipulator with the `cout` object. Display an explanation and then display the values again. The precision remains set at 2 from the earlier statement. Add the return statement and the closing curly brace for the function.

```cpp
cout << fixed;
cout << "After fixed is added" << endl;
for(x = 0; x < ARRAY_SIZE; ++x)
{
    cout.width(FIELD_SIZE);
    cout << values[x] << endl;
}
return 0;
}
```

- 6. Save the file as `DemoPrecision.cpp`. Compile and run the program. The output appears in Figure 13-41. The first loop execution shows the calculated values stored in the array. In the second loop, each array element is shown with a precision of 2. In other words, each line shows the two most significant digits, 2 and 3, in their proper position relative to the decimal point. In the third loop, after the `fixed` manipulator has been called, each value is shown with two significant digits to the right of the decimal point.

![](img/931ae0131a3043a96531f0f62c6ccd8c_679_0.png)

Figure 13-41 Output of DemoPrecision.cpp

## CREATING A MANIPULATOR

In the next set of steps, you create a manipulator that formats student grade point averages so they all display to three decimal places in a field that is seven characters wide.

- 1. Open a new file in your C++ editor. Type the first statements you need as follows:

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
```

- 2. Create the function that actually does the work of creating a properly formatted grade point average. The function takes ostream reference as an argument and uses it to set the precision and display grade point averages in a seven-character field.

```cpp
ostream& gpa(ostream& s)
{
 s << setprecision(3);
 s << fixed;
 s.width(7);
 return s;
}
```

- 3. Begin a main() function that declares a constant to use as an array size and declares an array that can hold grade point averages. Also declare an integer that will be used to loop through the array.

```cpp
int main()
{
 const int NUM = 10;
 double gradePoints[NUM];
 int x;
}
```

- 4. Write a for loop that prompts the user for grade point averages and loads them into the array. Displaying the value of the loop control variable plus 1 allows the user to keep track of his progress.

```cpp
for (x = 0; x < NUM; ++x)
{
 cout << "Enter grade point average for student " <<
 (x + 1) << " : ";
 cin >> gradePoints[x];
}
```

- 5. Display an explanation, then use another for loop to display the entered grade point averages. In the cout statement, you use the gpa manipulator to ensure that each grade point average displays using the same format. Include the return statement and a closing curly brace for the main() function.

```cpp
cout << endl << "Grade point averages are " << endl;
for (x = 0; x < NUM; ++x)
 cout << gpa << gradePoints[x] << endl;
return 0;
}
```

- 6. Save the program as **GPAManipulator.cpp**. Compile and run the program. When you are prompted for grade point averages, enter some without decimal parts, and others with varying numbers of digits to the right of the decimal point. Figure 13-42 shows a typical execution in which the user has entered grade point averages that are all displayed with three decimal places and right-aligned in their fields.

![](img/931ae0131a3043a96531f0f62c6ccd8c_681_0.png)

Figure 13-42 Typical execution of GPAManipulator program

## WRITING TO AND READING FROM A FILE

In the next set of steps, you open a file for output, write some friends' names to it, close it, reopen the file for input, and read and display the names.

- 1. Open a new file in your C++ editor and enter the `include` and `using` statements you need

```cpp
#include<iostream>
#include<fstream>
#include<string>
#include<iomanip>
using namespace std;
```

- 2. Start the `main()` function by declaring a string variable to hold friends' names, an integer to count the names, and a constant character pointer to hold the filename. You must use a constant `char` pointer instead of a `string` because that is the data type required by the `ifstream` and `ofstream` constructors. Use the filename in the output file constructor. Also define an input file, but do not open it yet.

## CHAPTER THIRTEEN

```cpp
int main()
{
    string name;
    int count;
    const char * FILENAME = "MyFriends.txt";
    ofstream writingFile(FILENAME);
    ifstream readingFile;
}
```

> Instead of storing the data file in the default folder in your program, you might prefer to use a full path as the file name, for example:
> const char * FILENAME = "c:\\temp\\MyFriends.txt";

- 3. Test whether the output file was opened successfully; if not, display a message. The rest of the program statements execute in the else clause, that is, only if the file was opened successfully. Otherwise, prompt the user for the name of a friend and, while the user does not indicate end-of-file, write the name to the output file and prompt for a new name.

```cpp
if(!writingFile.good())
    cout << "File could not be opened for writing" <<
     endl;
else
{
    cout << "Enter a name or end-of-file to quit ";
    while(cin >> name)
    {
        writingFile << name << endl;
        cout << "Enter a name or end-of-file to quit ";
    }
}
```

- 4. Close the output file and then open it for input. Set the count to 0.

```cpp
writingFile.close();
readingFile.open(FILENAME);
count = 0;
```

- 5. Test whether the file was opened successfully and issue a message if it was not. Otherwise, read the names in a loop. Add 1 to the count variable each time a record is read, and display the count and the name. At the end of the list of names, display the final count. After the closing brace for the if statement, add the return statement and the closing brace for the program.

```cpp
if(!readingFile.good())
    cout << "File could not be opened for reading" <<
    endl;
else
{
    while(readingFile >> name)
    {
        ++count;
        cout << "Friend #" << count << " " <<
        name << endl;
    }
    cout << endl << "Total number of friends is " <<
    count << endl;
    return 0;
}
```

- 6. Save the file as FriendsFile.cpp. Compile and run the program. Enter any number of friends' names. A typical execution looks like Figure 13-43.

33 Some operating systems do not discard characters in a file's input buffer when a program ends. Therefore, if you use the name MyFriends.txt as the name of your program's output file, you might not be able to view the file's contents as myfriends.txt.

![](img/931ae0131a3043a96531f0f62c6ccd8c_683_0.png)

Figure 13-43 Typical execution of FriendsFile.cpp

- 7. Open a text editor such as Notepad. Open the MyFriends.txt file in the editor and confirm that the list of names appears in the output file.

## CHAPTER SUMMARY

Like other C++ objects you have created, cout and cin are members of a class. They use inheritance and polymorphism; they have all the characteristics of other class objects. They are class members of ostream. In C++, a stream is a sequence of bytes used in an input or output operation. C++ provides both low-level and high-level input/output (I/O) capabilities.

The creators of C++ have overloaded >> to work to input all built-in data types. When you include iostream at the top of your program files, you gain access to these functions as well as the get(), ignore(), getline() and other input functions.

Besides the overloaded insertion operator, the ostream class provides other useful output functions including setf(), unsetf(), width(), and precision().

A manipulator (or a manipulator function) is used to manipulate, or change, the state of the cout object. When you use a manipulator, you use the insertion operator with the cout object. The fixed manipulator allows you to output a specified number of decimal places. Many other manipulators have been coded and placed in libraries included with your C++ compiler; you can use the endl, setprecision(), setw(), setiosflags(), resetiosflags(), oct, hex, and showbase manipulators.

When you create a manipulator function, the desired results become much clearer. Any output manipulator function you create should take as an argument an instance of ostream as a reference. It also should return the same reference. This approach allows manipulators to be chained or stacked with other calls to the cout insertion operator.

When you store data items in a computer system, you use a persistent storage device, such as a disk or a CD. The term “permanent storage device” also is used to describe disks and similar devices. Temporary data storage exists in computer memory. You can store data on a disk (or other persistent storage device) as a simple stream of characters. However, it is common practice to store data in a data hierarchy, which represents the relationships between the sizes of data units that business professionals most often use. A data field represents one piece of data, such as a first or last name. A data record consists of a number of data fields that are logically connected because they pertain to the same entity. A data file contains records that are logically related.

To perform file output, you must instantiate your own member of the fstream or ofstream class. When you call an fstream or ofstream constructor, you can use a filename as an argument; the constructor then will open the file. If you don’t provide a filename as an argument when you instantiate an fstream or ofstream object, and then you create the object, no file is opened. However, you can explicitly open the file later with the open() member function. The end-of-file indicator is a key combination that indicates completion of data entry.

To read a file from within a program, you can create an object that is an instantiation of the ifstream class.

Besides simple data fields, in object-oriented programs you can write objects to disk files. Because fstream, ifstream, and ofstream are all descendants of ostream, a class’s friend functions that read data from the keyboard with cin and write data to the screen with cout also can be used to read from and write to files.

Sequential file processing, in which records are processed in the order in which they are stored, is very efficient when all or nearly all of the records in a file must be accessed. For interactive applications, however, you want to use random access processing or direct access processing to find a record immediately without reading every record in sequence.
