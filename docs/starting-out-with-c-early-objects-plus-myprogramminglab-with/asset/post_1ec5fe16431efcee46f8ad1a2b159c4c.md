
- 12.12 itoa(127, strValue, 10);
- 12.13 Tom Talbert Tried Trains
- Dom Dalbert Dried Drains

## Chapter 13

- 13.1 istream, istringstream, and ifstream
- 13.2 ostream, ostringstream, and ofstream
- 13.3 To specify a file open mode.
- 13.4 Closing the file sooner than later frees up operating system resources and prevents loss of data written to the file in the event of an abnormal termination.
- 13.5 ios::app
- 13.6 ios::trunc
- 13.7 A new file of the given name is created and opened for output.
- 13.8 The contents of the file are discarded and the file is opened for output.

```
13.9 int a, b;
cout << "Enter two octal numbers " ;
cin >> oct >> a >> b;
cout << "The octal sum is " << oct << a + b;
```

```
13.10 int a, b;
cout << "Enter hexadecimal numbers" ;
cin >> hex >> a >> b;
cout << "The hexadecimal sum is " << hex << a + b << endl;
cout << "The decimal sum is " << dec << a + b;
```

```
13.11 fstream fileObj("myfile.txt", ios::in);
```

```
13.12 #include <cstdlib>
#include <iostream>
#include <iomanip>
using namespace std;
int main(int argc, char** argv)
{
const int SIZE = 5;
string names[SIZE] = {"Alfonso", "Bella", "Clinton",
"Dave", "Elaine"};
int numbers[SIZE] = {12, 56, 23, -45, 9};
for (int k = 0; k < SIZE; k++)
{
cout << left << setw(20) << names[k]
<< right << setw(10) << numbers[k] << endl;
}
return 0;
}
```

```
#include<iostream>
#include <fstream>
using namespace std;
int main()
{
    fstream outFile;
    outFile.open("output.txt", ios::out);
    outFile << "Today is the first day\n";
    outFile << "of the rest of your life.\n";
    return 0;
}
```

It reports when the end of a file has been encountered.

```
Run
Spot
run
See
Spot
run
```

The >> operator considers whitespace characters as delimiters and does not read them. The getline( ) member function does read whitespace characters.

The getline function reads a line of text; the get function reads a single character.

Writes a single character to a file.

1e+002 1.7 8.6 7.8 5.1

```
#include <cstdlib>
#include <iostream>
#include <fstream>
#include <cctype> // Needed for toupper
using namespace std;
int main()
{
    cout << "This program allows you to add names and phone\n";
    cout << "numbers to phones.dat.\n";
    fstream namesFile("phones.dat", ios::out|ios::app);
    if (!namesFile) { cout << "Error "; return 1;}
    string name, phone;
    char add;
    do
    {
        cout << "Do you wish to add an entry? ";
        cin >> add;
        cin.ignore();
        if (toupper(add) == 'Y')
        {
            cout << "Name: ";
            getline(cin, name);
            namesFile << name << " ";
            cout << "Phone Number: ";
            getline(cin, phone);
            namesFile << phone << endl;
        }
    } while (toupper(add) == 'Y');
    namesFile.close();
    return 0;
}
```

- 13.21
```
#include <cstdlib>
#include <iostream>
#include <fstream>

using namespace std;

int main(int argc, char** argv)
{
fstream data1("data1.txt", ios::in);
fstream data2("data2.txt", ios::in);
fstream data3("data3.txt", ios::out);
if (!data1 || !data2 || !data3)
{
cout << "Trouble opening files.";
return 1;
}

for (char ch = data1.get(); ch != EOF; ch = data1.get())
data3.put(ch);
data1.close();
for (char ch = data2.get(); ch != EOF; ch = data2.get())
data3.put(ch);
data2.close();
data3.close();

return 0;
}
```

- 13.22 Character representation: “479”
ASCII codes: 52 55 57

- 13.23 The << operator writes text to a file. The write member function writes binary data to a file.

- 13.24 The first argument is the starting address of the section of memory, which is to be written to the file. The second argument is the size, in bytes, of the item being written.

- 13.25 The first argument is the starting address of the section of memory where information read from the file is to be stored. The second argument is the size, in bytes, of the item being read.

- 13.26 A field is an individual piece of information pertaining to a single item. A record is made up of fields and is a complete set of information about a single item.

- 13.27 file.write(reinterpret_cast<char *>(&cust), sizeof(cust));

- 13.28 seekg moves the file's read position (for input) and seekp moves the file's write position (for output).

- 13.29 tellg reports the file's read position and tellp reports the file's write position.

- 13.30

| Flag | Meaning |
|------|---------|
| ios::beg | The offset is calculated from the beginning of the file |
| ios::end | The offset is calculated from the end of the file |
| ios::cur | The offset is calculated from the current position |

- 13.31 0

- 13.32

| Statement | Effect |
|-----------|--------|
| `file.seekp(100L, ios::beg);` | Moves the write position to the one hundred first byte (byte 100) from the beginning of the file. |
| `file.seekp(-10L, ios::end);` | Moves the write position to 10 bytes before the end of the file. |
| `file.seekp(-25L, ios::cur);` | Moves the write position 25 bytes backward from the current position. |
| `file.seekp(30L, ios::cur);` | Moves the write position 30 bytes forward from the current position. |

- 13.33

| File open mode | Description |
|----------------|-------------|
| `file.open("info.dat", ios::in \| ios::out);` | Input and output |
| `file.open("info.dat", ios::in \| ios::app);` | Input and output. Output will be appended to the end of the file. |
| `file.open("info.dat", ios::in \| ios::out \| ios::ate);` | Input and output. If the file already exists the program goes immediately to the end of the file. |
| `file.open("info.dat", ios::in \| ios::out \| ios::binary);` | Input and output, binary mode |

## Chapter 14

- 14.1 A simple case of the problem that can be solved without recursion.
- 14.2 The function calls itself with no way of stopping. It creates an infinite recursion.
- 14.3 10
- 14.4 In direct recursion, a recursive function calls itself. In indirect recursion, function A calls function B, which in turn calls function A.

## Chapter 15

- 15.1 Let p be a pointer pointing to an object ob of a class that is part of an inheritance hierarchy. In general, p will be a pointer to some base class B, and the object ob will be an instance of a class D derived from B. Let f be a member function of B that is overridden in D. If the call p->f() is being made, static binding will call the version of f that is in the class B. Static binding will select the function to call based on the type of the pointer and will do so at compile time. Dynamic binding will wait until runtime and will select the version of f that is in D, the class of the object.

- 15.2 Dynamically
- 15.3 1
- 5
- 15.4 2
- 2
- 15.5 2
- 1
- 15.6 2
- 15.7 The body of the function is replaced with = 0;
- 15.8 It cannot be used to instantiate objects.
- 15.9 A) Inaccessible
- B) Protected
- C) Protected
- D) Inaccessible
- E) Protected
- F) Public
- G) Private
- H) Protected
- I) Public

## Chapter 16

- 16.1 The try block contains one or more statements that may directly or indirectly throw an exception. The catch block contains code that handles, or responds to an exception.
- 16.2 The entire program will abort execution.
- 16.3 Each exception must be of a different type. The catch block whose parameter matches the data type of the exception handles the exception.
- 16.4 With the first statement after the try/catch construct
- 16.5 By giving the exception class a member variable, and storing the desired information in the variable. The throw statement creates an instance of the exception class, which must be caught by a catch statement. The catch block can then examine the contents of the member variable.
- 16.6 When it encounters a call to the function

```
template <class T>
int minPosition(T arr[], int size)
{
    int minPos = 0;
    for (int k = 1; k < size; k++)
    {
        if (arr[k] < arr[minPos])
            minPos = k;
    }
    return minPos;
}
```

- 16.8 That the operator has been overloaded by the class object

- 16.9 First write a regular, nontemplated version of the function. Then, after testing the function, convert it to a template.

- 16.10 List<int> myList;

```
template <class T>
class Rectangle
{
   private:
      T width;
      T length;
      T area;

   public:
      void setData(T W, T L)
      { width = W; length = L;}
      void calcArea()
      { area = width * length; }
      T getWidth()
      { return width; }
      T getLength()
      { return length; }
      T getArea()
      { return area; }
};
```

## Chapter 17

- 17.1 A data member contains the data stored in the node. A successor pointer points to the next node in the list.
- 17.2 A pointer to the first node in the list
- 17.3 The successor pointer in the last node will have a value of NULL.
- 17.4 A data structure that contains a pointer to an object of the same data structure type
- 17.5 Appending a node is adding a new node to the end of the list. Inserting a node is adding a new node in a position between two other nodes.
- 17.6 Appending
- 17.7 We need a pointer to the previous node so we can set its successor pointer to the new node.
- 17.8 A) Remove the node from the list without breaking the links created by the next pointers.
- B) Delete the node from memory.
- 17.9 Because there is probably a node pointing to the node being deleted. Additionally, the node being deleted probably points to another node. These links in the list must be preserved.
- 17.10 The unused memory is never freed, so it could eventually be used up.
