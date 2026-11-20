
### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char str[10];
clrscr();
cout<<"Enter any string = ";
cin.read(str, 10);
cout<<"The entered string is = "<<str;
getch();
return 0;
}
```

### Program # 18

Write a program that reads a string from the keyboard using the peek() function and checks either an entered string is alphabetic string, numeric value or special characters string.

### Program

```cpp
#include <iostream>
#include<conio.h>
using namespace std;
int main ()
{
int ascii;
int num;
char str[20];
char spstr[20];
cout << "Enter an integer value or a string = ";
ascii = cin.peek();
if (ascii >= 48 && ascii <= 57)
{
cin>>num;
cout<<"You entered an integer value = "<<num<<"\n";
}
else
{
if((ascii >= 65 && ascii <= 90) || (ascii >= 97 && ascii <= 122))
{
cin>>str;
cout<<"You entered an alphabetic string = "<<str;
}
else
{
cin>>spstr;
cout<<"You entered special characters string = "<<spstr;
}
getch();
return 0;
}
```

### Program # 19

Write a program that accepts only numeric characters in the entering string and do not accept the other characters.

### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int ascii;
char *str;
cout<<"Enter only numeric characters in the string = ";
ascii = cin.peek();
if(ascii >= 48 && ascii <= 57)
{
cin>>str;
cout<<"You entered the numeric character's string = "<<str;
}
else
cout<<"Only numeric characters are valid";
getch();
return 0;
}
```

## The ostream Class

The class ostream means output stream. This class is derived from the ios class. It is declared for different output operations on the stream. The member functions and member data of ios_base and ios classes are inherited in this class and also various member functions are declared in this class for formatted and unformatted operations on the output stream. The member functions of this class are used to write and format output as sequences of characters. This class provides three standard objects cout, cerr, and clog. The member functions of this class can be called through these objects. Following are the details of the member functions of this class:

| Function | Description and Declarations |
|---|---|
| flush() | This function is used to flush the output stream. Following is its general declaration: `flush();` |
| put() | This function is used to insert or write a character in a file. It inserts a single character in a file at a time. Following is its general declaration: `put(char ch);` The argument ch takes a character and inserts it in a file. It also inserts contents of a character variable into a file. To insert a character it must be enclosed with single quotes. |
| write() | This function is used to insert a string (including null character) in a file from the input stream. Following is its general declaration: `write(const char *Array_name, int Array_size);` This function takes two arguments. The first argument Array_name specifies the name of the character array and the second argument Array_size specifies the size of the character array. |
| tellp() | This function is used to return position of the put pointer in the stream. The put pointer is a position where the next output operation performs in the stream. If we want to insert new data in the stream then the insertion process will start from the put pointer position. Following is its general declaration: long tellp(); |
| seekp() | This function is used to set position of the put pointer or insertion pointer in the stream. It moves the current position of the put pointer to a specified position in the stream. If we want to insert new text on a specified position in a file then this function is used to move the file pointer (put pointer) to that specified position where we want to insert new text. Following are the general declarations of this function: seekp(long position); seekp(long position, seek_dir); The first declaration moves the file pointer (put pointer) from the position returned by tellp( ) function to a specified position either in forward or in backward direction in the stream. To move the file pointer in the backward direction we subtract our specified position value from the returned value of the tellp( ) function while to move the file pointer in the forward direction we add our specified position value to the returned value of the tellp( ) function. The second declaration moves the file pointer in the stream with respect to three constant values that are cur, beg, and end. These constant values are current position of the stream, beginning of the stream, and end of the stream respectively and they are defined in the ios_base class. The second argument seek_dir takes one of these constant values. For example if we want to move the file pointer to two positions backward from the current position then we use the following declaration of the seekp( ) function: seekp(-2, ios::cur); Similarly to move the file pointer to two positions forward we use the following declaration of the seekp( ) function: seekp(2, ios::cur); To move the file pointer to three positions backward from the end of the file then we use the following declaration of the seekp() function: seekp(-3, ios::end); Similarly to move the file pointer to three positions forward from the beginning of the file we use the following declaration of the seekp() function: seekp(3, ios::beg); |

## Stream Manipulators

Manipulators are tools that provide facility to format the output stream. The stream manipulators are actually built-in functions defined for different formatting of the output stream. These built-in functions are declared in the header file iomanip.h. Therefore, to use these functions we must include this header file in our program. Manipulators are related with the ostream class and they are used with the ostream object cout. Following is the details of the different manipulators available in C++ programming language:

| Manipulator | Description and Declaration |
| :--- | :--- |
| setw(int n) | This manipulator is used to set the text field width for the output stream. A text field is the combination of columns and it is actually a container in which we place the output. The setw( ) manipulator function works same as width( ) function of ios class. This function also takes a single integer argument. To set the text field width we give the size of the width to the argument of this function. For example if we want to display five characters text then we set the text field width 5, similarly if we want to display 2 characters text then we set the text field width 2 and so on. The Program # 21 demonstrates this manipulator function in details. |
| setprecision(int n) | This manipulator is used to set precision for the floating-point value. Precision means the number of digits after the decimal point in a floating-point value. This manipulator function takes a single integer argument. The argument of this manipulator function indicates the number of digits we want to display after the floating-point. This manipulator function works same as precision( ) member function of ios class. |
| setfill(char ch) | This manipulator is used to fill the text field with a specified character. It is usually used after the setw manipulator to fill the unused columns of the text field. If a value does not entirely fill the text field then this manipulator is used to fill the remaining unused columns of the text field. To fill the unused columns of the text field, a specified character is placed for the argument of the setfill( ) manipulator for filling. For example, if we define the width of the text field 10 and we enter a text containing only five characters or numeric value that contains five digits then it will occupy only five columns of the text field. Now if we want to fill the remaining five columns of the text field with a specified character such as *, -, +, &, $, #, @ and ^ etc then we give that specified character to the argument of this manipulator. This manipulator works same as fill () member function of ios class. |
| setbase(int base) | This manipulator is used to set the base of the number system. |
| endl | This manipulator means end of line. It writes a new line character to the stream. After using this manipulator the remaining output will be displayed in a new line of the screen. |

### Program # 20

Write a program that displays two messages on two separate lines of the screen

### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout<<"Welcome"<<endl;
cout<<"Pakistan";
getch();
return 0;
}
```

Following would be the output of this program:
Welcome
Pakistan

The above program will be displayed “Welcome” on the first line while “Pakistan” on the second line of the screen due to endl manipulator.
