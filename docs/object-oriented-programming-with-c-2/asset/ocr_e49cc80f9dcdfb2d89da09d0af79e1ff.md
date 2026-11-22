in it. The following segment of code is responsible for reading each string from the file and displaying on the screen:

```
while(!fin.eof())
{
    fin.getline(str, 20);
    cout << str << "\n";
}
```

As long as the end of the file is not reached, each string from the file is read into the char array str and it is displayed on the screen. The file strings.dat is then closed with the statement fin.close(). Note once again that closing the file explicitly with the use of close() is not mandatory. This is because the object goes out of scope after the main() is exited and it gets destroyed since the destructor of the class ifstream, of which fin is an object, gets executed. Once the destructor gets executed, the file represented by the object would also be closed.

# 18.6.3 Mixed Data I/O—The Overloaded Insertion Operator (<<) and Extraction Operator (>>)

The insertion operator << has been overloaded to write built-in type (int, char, float, etc.) data onto files.

```
fout << 125 << "\n";
fout << 's' << "\n";
fout << 123.56 << "\n";
```

where fout is an object of ofstream type, are all valid statements and they write the values to the right of the extraction operator << onto the file represented by the stream object fout. It is important to note that the new line character delimits each data item in the file. It is required because a text file is organized into lines of text and this property is used while reading the data items from the file.

Similarly, the extraction operator >> has also been overloaded to read built-in type (int, char, float, etc.) data from files.

```
fin >> i;
fin >> c;
fin >> f;
```

where fin is an object of ifstream type, are all valid statements and they read the values delimited by the new line character from the file represented by the object fin into the variables i, f and c.

Program 18.3 Creating a File Consisting of Mixed Types of Data and Read the Data from the File

```
#include <fstream.h>
int main(void)
{
    ofstream fout;
    int i = 2345;
    float f = 315.25;
    char c = 'a';
```