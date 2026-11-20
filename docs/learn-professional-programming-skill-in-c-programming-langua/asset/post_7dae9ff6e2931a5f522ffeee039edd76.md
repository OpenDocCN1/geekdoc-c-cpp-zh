
## Program # 21

Write a program that displays two messages on the same line of the screen in such a way that the second message will display after five columns from the last character of the first message.

## Program

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
cout<<"Welcome"<<setw(14)<<"Pakistan";
getch();
return 0;
}
```

Following would be the output of this program:
Welcome Pakistan

In the above program the width of the first text field is 14 columns and size of the first text is 7 characters. Therefore, it occupied only the first 7 columns of the text field and the remaining seven columns of the text field are empty. The second text “Pakistan” is displayed on the same line outside from the text field after 14 columns of the screen because the first 14 columns of the screen are allocated to the first text.

## Program # 22

Write a program that sets a floating-point precision and displays only three digits after the decimal point of any float value.

## Program

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
float value = 2.45671;
cout<<setprecision(3)<<value;
getch();
return 0;
}
```

This program would display the following output:
2.457

The above program will always display three digits after the decimal point of any float value and will skip the remaining digits.

## Program # 23

Write a program that sets different floating-point precisions for float value and displays the result of 33/9 in different precision settings.

## Program

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main( )
{
float result;
result = (float) 33/9;
//Display five digits after the decimal point
cout<<setprecision(5);
cout<<result<<"\n";
result = (float) 33/9;
//Display four digits after the decimal point
cout<<setprecision(4);
cout<<result<<"\n";
result = (float) 33/9;
//Display three digits after the decimal point
cout<<setprecision(3);
cout<<result<<"\n";
result = (float) 33/9;
//Display two digits after the decimal point
cout<<setprecision(2);
cout<<result<<"\n";
result = (float) 33/9;
//Display one digit after the decimal point
cout<<setprecision(1);
cout<<result<<"\n";
getch();
return 0;
}
```

Following would be the output of this program:
3.66667
3.6667
3.667
3.67
3.7

## Program # 24

Write a program that defines the text field width 7, displays the output of above program in text fields, and fills the preceding empty columns of the text fields by ‘#’ symbol.

## Program

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
float result;
cout<<setfill('$');
result = (float) 33/9;
cout<<setw(7); //set the text field width 7
//Display five digits after the decimal point
cout<<setprecision(5);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display four digits after the decimal point
cout<<setprecision(4);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display three digits after the decimal point
cout<<setprecision(3);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display two digits after the decimal point
cout<<setprecision(2);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display one digit after the decimal point
cout<<setprecision(1);
cout<<result<<"\n";
getch();
return 0;
}
```

Following would be the output of this program:

```
3.66667
#3.6667
##3.667
###3.67
####3.7
```

## The iostream Class

This class is derived from both the iostream and ostream classes and it is used for the input and output operations on the stream. The objects of this class inherit all the member functions and member data of istream and ostream classes. The following diagram shows the relationship of the stream classes:

![](img/0e3637a7676877edf76226450b62eb23_459_0.png)

## File stream

A File is the collection of data stored in the computer hard disk. The data of a file is permanently stored in the computer disk and it can be retrieved, updated, and deleted. The C++ programming language allows us to perform different operations on the disk files. We can perform different operations on the disk files such as create new files, delete the existence files from the disk, update the existence files of the disk, and searching in the files etc. The C++ programming language also allows us to read data from the disk files and write data into the disk files and save it permanently in the computer memory. The secondary storage memory devices are used to store the data permanently in the form of files. The C++ programming language provides special stream classes that are called file stream classes. These stream classes are used to perform the Input/output operations on the disk files. The file stream classes are declared in the header file fstream.h. Therefore, we must include this header file and the iostream.h header file while using the disk Input/output stream classes. Following is the details of the file stream classes:

- ifstream Class
- ofstream Class
- fstream Class

### The ifstream Class

The ifstream means input file stream. The objects of this class read data from the disk files and send it to the output devices. It is derived from the istream class. The member functions of the ios_base, the ios, and the istream classes are inherited in this class. If we want to read data from any disk file then first we create an object of this class, opens a specified file through the object of this class then we read data from the open file. When we read the data then we close the open file and destroy the object. Following is the general syntax to declare the object of this class:

```
ifstream object_name;
```

### Member Functions of ifstream Class

The ifstream class provides the following member functions:

| Function | Description and Declaration |
| :--- | :--- |
| open() | This function is used to open a disk file in a specified mode for reading the data. Following is its general declaration: `void open(const char *filename, mode);` This function takes two arguments. The first argument `filename` specifies a constant string containing the name of a disk file we want to open. The second argument `mode` specifies the mode in which we want to open the file. The argument `mode` is an object of type `openmode` that contains one or more bit mask values that are defined in the `ios_base` class and inherited in the `ios` class. Following are the different constant values defined for the mode argument: **ios::app**: This constant value is used to add data at the end of the file. It moves the file pointer to the end of the file and appends the read data at the end of the existing data in the file. **ios::ate**: This constant value is used to open a file and move the current position of the file pointer to the end of the file. **ios::binary**: This constant value is used to open a file in binary mode. **ios::in**: This constant value is used to open a file for reading only. **ios::out**: This constant value is used to open a file for writing only. **ios::trunc**: This constant value is used to erase the contents of the existing file. If a file is opened in this mode then it removes its previous contents and set its size to zero. |
| close() | This function is used to close the currently opened file. Following is its general declaration of this function: `void close(void);` |
| is_open() | This function is used to check a file either it is open or not. If a file is already open then this function returns true or non-zero value otherwise it returns false or zero. Following is its general declaration: `int is_open(void);` |
| rdbuf() | This function is used to return the file buffer. Following is its general declaration: `filebuf * rdbuf();` |

### The ofstream Class

The ofstream means output file stream. The objects of this class read data from the input devices and write it into the disk files. It is derived from the ostream class. The member functions of the ios_base, the ios, and the ostream classes are inherited in this class. If we want to write data in any disk file then we create an object of this class, open a specified file through the object of this class and then we write data into the open file. When we write data in the disk file then we close the open file and destroy the object. Following is the general syntax to declare the object of the ofstream class:

```
ofstream object_name;
```

### Member Functions of ofstream Class

This class provides three member functions that are open(), is_open(), and close(). These functions have already covered in details in the above table of the ifstream member functions:

## Program # 25

Write a program that reads a character from the keyboard and store it in the disk file.

## Program

```cpp
#include<iostream>
#include<fstream>
#include<conio.h>
using namespace std;
int main()
{
    ofstream r; //create an object of class ofstream
    char ch;
    r.open("test.txt", ios::app); //open a file "test.txt" in append mode
    cin.get(ch); //read a character from the keyboard
    r<<ch; //write a character into the file
    r.close(); //close a file
    getch();
    return 0;
}
```
