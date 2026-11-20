
| Function | Description |
|---|---|
| getline() | This function is used to read a string or line of text from the input stream. This function reads characters until we enter a new line character or a delimiting character. The characters reading process also stops if end of the file is reached in the input sequence or if an error occur during the input operation. It reads characters and stores them into a character array. Following are the general declarations of this function:
getline(char *Array_name, int Array_size);
getline(char *Array_name, int Array_size, char delim_char);
The first argument Array_name specifies the name of a character array. The second argument Array_size specifies the size of the character array. The third argument in the second declaration delim_char is a delimiting character. This argument is optional, if it is not specified then the function considers ‘\n’ (a newline character) to be the delimiting character. The getline() function reads characters from the input stream until the numbers of characters we entered are equal to the value of the second argument Array_size or if we enter a new line character. To retrieve characters from the character array Array_name, the member function gcount() is used to count the number of entered characters in the character array. |
| ignore() | This function ignores a specified character in the input stream specified by its second argument. Following is its general declaration:
ignore(int num_char, int specified_character);
This function takes two arguments. The first argument num_char specifies the maximum number of characters to read and ignore. The second argument specified_character takes the ASCII code of the specified character we want to ignore from the input stream. This argument also takes a specified character instead of ASCII code within single quotes. |
| peek() | This function is used to read and return the next characters without extraction. It returns characters from the keyboard without extraction and returns their ASCII codes to the integer variable. Following is its general declaration:

int peek(); |
| putback() | This function is used to duplicate or replace a given character into the input stream. When we want to duplicate or replace a character in the input stream then we give that specified character to the argument of the putback() function. Following is its general declaration:

putback(char);

The argument of this function takes a specified character we want to duplicate in the input stream. It duplicates a single character at a time found anywhere in the input stream. |
| read() | This function is used to read a string from the input stream and extract it into an array provided by this function. This function works same as the getline() function but in case of this function the reading process does not stop by a new line character. It reads characters until the numbers of characters we entered are equal to the size of the array. When the numbers of characters we entered are equal to the size of the array then it automatically stops the reading process for the current declared array. Following are the general declarations of this function:

read(signed char *Array_name, int Array_size);
read(unsigned char *Array_name, int Array_size);

This function takes two arguments. The first argument Array_name specifies the name of the character array and the second argument Array_size specifies the size of the character array. To retrieve characters from the character array Array_name, the member function gcount() is used to count the number of characters in the character array. |

## tellg()

This function is used to return position of the get pointer in the stream. The get pointer is a position where the next input operation performs in the stream. If we want to read data from the disk file then the reading process starts from the get pointer position. Following is its general declaration:

long tellg();

## seekg()

This function is used to set position of the get pointer in the stream. It moves the current position of the get pointer to a specified position in the stream. If we want to read data from a disk file then this function is used to move the file pointer (get pointer) to that specified position from where we want to read the data. Following are the general declarations of this function:

seekg(long position);
seekg(long position, seek_dir);

The first declaration moves file pointer (get pointer) from the position returned by tellg() function to a specified position either in forward or backward direction in the stream. To move the file pointer in the backward direction we subtract our specified position value from the returned value of the tellg() function while to move the file pointer in the forward direction we add our specified position value to the returned value of the tellg() function.

The second declaration moves file pointer in the stream with respect to three constant values that are cur, beg, and end. These constant values are current position of the stream, beginning of the stream, and end of the stream respectively and they are defined in the ios_base class. The second argument seek_dir takes one of these constant values. For example if we want to move the file pointer two positions backward from the current position then we use the following declaration of the seekg() function:

```
seekg(-2, ios::cur);
```

Similarly, to move the file pointer two positions forward then we use the following declaration of the seekg() function:

```
seekg(2, ios::cur);
```

To move the file pointer three positions backward from the end of the file then we use the following declaration of the seekg() function:

```
seekg(-3, ios::end);
```

Similarly to move the file pointer three position forward from the beginning of the file then we use the following declaration of the seekg() function:

```
seekg(3, ios::beg);
```

## Program # 12

Write a program that reads a character from the keyboard using the get() function and displays it on the screen using the cout object.

## Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char c;
cout<<"Enter any character = ";
cin.get(c);
cout<<"The character you entered is = "<<c;
getch();
return 0;
}
```

## Program # 13

Write a program that reads any character from the keyboard using the get() function and displays its ASCII code on the screen.

## Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int ascii;
cout<<"Enter any character = ";
ascii = cin.get();
cout<<"The ASCII value of this character = "<<ascii;
getch();
return 0;
}
```

## Program # 14

Write a program that reads a character from the keyboard using the get() function and checks either an entered character is alphabetic character, numeric character or any other special character.

## Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
 int ascii;
 cout<<"Enter any character = ";
 ascii = cin.get();
 if(ascii >= 48 && ascii <= 57)
 cout<<"The entered character is a numeric character";
 else
 if((ascii >= 65 && ascii <= 90) || (ascii >= 97 && ascii <= 122))
 cout<<"The entered character is an alphabetic character";
 else
 cout<<"The entered character is a special character";
 getch();
 return 0;
}
```

## Program # 15

Write a program that reads a string from the keyboard using the getline() function and displays it on the screen using the cout object.

## Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char str[10];       //array of characters
cout<<"Enter any string = ";
cin.getline(str, 10);
cout<<"Your string is = ";
cout<<str;
getch();
return 0;
}
```

In the above program the function getline() reads a string up to ten characters long from the keyboard. If a string exceeds ten characters then it ignores the remaining characters and accepts only ten characters long string.

## Program # 16

Write a program that reads a string using the getline() function and finds its length using the gcount() function.

## Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char str[10];
cout<<"Enter any string = ";
cin.getline(str, 10);
cout<<"The number of characters in the string are = "<<cin.gcount();
getch();
return 0;
}
```

## Program # 17

Write a program that reads a string from the keyboard using the read() function and displays it on the screen.
