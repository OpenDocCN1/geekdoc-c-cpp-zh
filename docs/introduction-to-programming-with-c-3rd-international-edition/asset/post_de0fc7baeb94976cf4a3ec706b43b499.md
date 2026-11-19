
```cpp
// Create an input file
inout.open("temp.txt", ios::in);
// Read a string
string city;
inout >> city;
cout << "End of file (no errors) " << endl;
showState(inout);
inout.close();
// Attempt to read after file closed
inout >> city;
cout << "Bad operation (errors) " << endl;
showState(inout);
return 0;
}
void showState(const fstream &stream)
{
    cout << "Stream status: " << endl;
    cout << " eof(): " << stream.eof() << endl;
    cout << " fail(): " << stream.fail() << endl;
    cout << " bad(): " << stream.bad() << endl;
    cout << " good(): " << stream.good() << endl;
}
```

Normal operation (no errors)
Stream status:
eof(): 0
fail(): 0
bad(): 0
good(): 1
End of file (no errors)
Stream status:
eof(): 1
fail(): 0
bad(): 0
good(): 0
Bad operation (errors)
Stream status:
eof(): 1
fail(): 1
bad(): 0
good(): 0

![](img/ee1edca5e149dc7b6a059a942086b278_529_0.png)

The program creates a fstream object using its no-arg constructor in line 10, opens temp.txt for output in line 13, and writes a string Dallas in line 14. The state of the stream is displayed in line 15. There are no errors so far.

The program then closes the stream in line 17, reopens temp.txt for input in line 20, and reads a string Dallas in line 24. The state of the stream is displayed in line 26. There are no errors so far, but the end of file is reached.

Finally, the program causes the stream in line 28 and attempts to read data after the file is closed in line 31, which causes an error. The state of the stream is displayed in line 33.

When invoking the showState function in lines 16, 26, and 33, the stream object is passed to the function by reference.

## 13.11 How do you determine the state of I/O operations?

VideoNote Binary I/O

## 13.7 Binary I/O

- text file
- binary file
- why binary file?

The ios::binary mode can be used to open a file for binary input and output.

So far, you have used text files. Files can be classified into text and binary. A file that can be processed (read, created, or modified) using a text editor such as Notepad on Windows or vi on UNIX is called a text file. All the other files are called binary files. You cannot read binary files using a text editor. They are designed to be read by programs. For example, the C++ source programs are stored in text files and can be read by a text editor, but the C++ executable files are stored in binary files and are read by the operating system.

### text versus binary I/O

Although it is not technically precise and correct, you can envision a text file as consisting of a sequence of characters and a binary file as consisting of a sequence of bits. For example, the decimal integer 199 is stored as the sequence of three characters, '1', '9', '9', in a text file, and the same integer is stored as an integer C7 in a binary file, because decimal 199 equals hex C7 (199 = 12 * 16^1 + 7). The advantage of binary files is that they are more efficient to process than text files.

> Note
> Computers do not differentiate binary files and text files. All files are stored in binary format, and thus all files are essentially binary files. Text I/O is built upon binary I/O to provide a level of abstraction for character encoding and decoding.

### ios::binary

Binary I/O does not require conversions. If you write a numeric value to a file using binary I/O, the exact value in the memory is copied into the file. To perform binary I/O in C++, you have to open a file using the binary mode ios::binary. By default, a file is opened in text mode. You used the << operator and put function to write data to a text file and the >> operator, get, and getline functions to read data from a text file. To read/write data from/to a binary file, you have to use the read and write functions on a stream.

### write function

## 13.7.1 The write Function

The syntax for the write function is

```
streamObject.write(const char * s, int size)
```

which writes an array of bytes in the type char*. Each character is a byte.

fstream object
string
write data
close file

### Listing 13.10 BinaryCharOutput.cpp

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
  fstream binaryio("city.dat", ios::out | ios::binary);
  string s = "Atlanta";
  binaryio.write(s.c_str(), s.size()); // Write s to file
  binaryio.close();
}

cout << "Done" << endl;

return 0;
}
```

Line 8 opens the binary file city.dat for output. Invoking binaryio.write(s.c_str(), s.size()) (line 10) writes string s to the file. Often you need to write data other than characters. You can use the reinterpret_cast operator. The reinterpret_cast operator can cast any pointer type to another pointer type of unrelated classes. It simply performs a binary copy of the value from one type to the other without altering the data. The syntax of using the reinterpret_cast operator is as follows:

```
reinterpret_cast<dataType>(address)
```

Here, address is the starting address of the data (primitive, array, or object) and dataType is the data type you are casting to. In this case for binary I/O, it is char*. For example, see the code in Listing 13.11.

### Listing 13.11 BinaryIntOutput.cpp

```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main()
{
fstream binaryio("temp.dat", ios::out | ios::binary);
int value = 199;
binaryio.write(reinterpret_cast<char*>(&value), sizeof(value));
binaryio.close();

cout << "Done" << endl;

return 0;
}
```

Line 9 writes the content in variable value to the file. reinterpret_cast<char*>(&value) cast the address of the int value to the type char*. sizeof(value) returns the storage size for the value variable, which is 4, since it is an int type variable.

Note For consistency, this book uses the extension .txt to name text files and .dat to name binary files.

## 13.7.2 The read Function

The syntax for the read function is

```
streamObject.read(char* address, int size)
```

The size parameter indicates the maximum number of bytes read. The actual number of bytes read can be obtained from a member function gcount. Assume the file city.dat was created in Listing 13.10. Listing 13.12 reads the bytes using the read function.

### Listing 13.12 BinaryCharInput.cpp

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
   fstream binaryio("city.dat", ios::in | ios::binary);
   char s[10]; // Array of 10 bytes. Each character is a byte.
   binaryio.read(s, 10);
   cout << "Number of chars read: " << binaryio.gcount() << endl;
   s[binaryio.gcount()] = '\0'; // Append a C-string terminator
   cout << s << endl;
   binaryio.close();
   return 0;
}
```

Number of chars read: 7
Atlanta

Line 7 opens the binary file city.dat for input. Invoking binaryio.read(s, 10) (line 9) reads up to 10 bytes from the file to the array. The actual number of bytes read can be determined by invoking binaryio.gcount() (line 11).
Assume that the file temp.dat was created in Listing 13.11. Listing 13.13 reads the integer using the read function.

### Listing 13.13 BinaryIntInput.cpp

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
   fstream binaryio("temp.dat", ios::in | ios::binary);
   int value;
   binaryio.read(reinterpret_cast<char*>(&value), sizeof(value));
   cout << value << endl;
   binaryio.close();
   return 0;
}
```

199

The data in the file temp.dat were created in Listing 13.11. The data consisted of an integer and was cast to bytes before stored. This program first read the data as bytes and then used the reinterpret_cast operator to cast bytes into an int value (line 9).

## 13.7.3 Example: Binary Array I/O

You can use the `reinterpret_cast` operator to cast data of any type to bytes and vice versa. This section gives an example in Listing 13.14 to write an array of `double` values to a binary file and read it back from the file.

### Listing 13.14 BinaryArrayIO.cpp

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    const int SIZE = 5; // Array size

    fstream binaryio; // Create stream object

    // Write array to the file
    binaryio.open("array.dat", ios::out | ios::binary);
    double array[SIZE] = {3.4, 1.3, 2.5, 5.66, 6.9};
    binaryio.write(reinterpret_cast<char*>(&array), sizeof(array));
    binaryio.close();

    // Read array from the file
    binaryio.open("array.dat", ios::in | ios::binary);
    double result[SIZE];
    binaryio.read(reinterpret_cast<char*>(&result), sizeof(result));
    binaryio.close();

    // Display array
    for (int i = 0; i < SIZE; i++)
        cout << result[i] << " ";

    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_533_0.png)

The program creates a stream object in line 9, opens the file `array.dat` for binary output in line 12, writes an array of `double` values to the file in line 14, and closes the file in line 15. The program then opens the file `array.dat` for binary input in line 18, reads an array of `double` values from the file in line 20, and closes the file in line 21. Finally, the program displays the contents in the array `result` (lines 24-25).

## 13.7.4 Example: Binary Object I/O

This section gives an example of writing objects to a binary file and reading the objects back from the file.

Listing 13.1 writes student records into a text file. A student record consists of first name, middle initial, last name, and score. These fields are written to the file separately. A better way of processing is to define a class to model records. Each record is an object of the `Student` class. Let the class be named `Student` with the data fields `firstName`, `mi`, `lastName`, and `score`, their supporting accessors and mutators, and two constructors. The class UML diagram is shown in Figure 13.4.
