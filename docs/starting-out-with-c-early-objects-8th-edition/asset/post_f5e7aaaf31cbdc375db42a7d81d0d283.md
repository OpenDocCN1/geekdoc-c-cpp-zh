
derived class when the base class already has a member function of the same name and parameter list. Overloading refers to the definition of different functions within the same class with the same name and *different* parameter lists. Overloading can also refer to the definition of different functions with different parameter lists at the global level.

## Gaining Access to an Overridden Member Function

If a derived class overrides a base class member function, member functions of the derived class that would have otherwise called the overridden base class member function will now call the version in the derived class. It is occasionally useful to be able to call the overridden version. In fact, the new member function of the derived class may want to call the base class member function that it is overriding. This is done by using the scope resolution operator to specify the class of the overridden member function being accessed. For example, a member function of `TFaculty` that is to call the `getName` function of `Person` can do so in this fashion:

```cpp
Person::getName();
```

Thus, a better version of the `TFaculty` class is the following. Note that the overriding function does not need to access any protected members of `Person`, but instead calls the public member function `getName`.

```cpp
class TFaculty : public Faculty
{
private:
    string title;
public:
    TFaculty(string fname, Discipline d, string title)
        : Faculty(fname, d)
    {
        setTitle(title);
    }

    void setTitle(string title) { this->title = title; }
    // Override getName() by calling Person::getName
    string getName( ) const
    {
        return title + " " + Person::getName( );
    }
};
```

Code for the program demonstrating this can be found in files `Pr11-22App.cpp`, `inheritance4.h`, and `inheritance4.cpp` on the book’s companion website.

## 11.14 Tying It All Together: Putting Data on the World Wide Web

The ability to generate output formatted in HTML (Hypertext Markup Language) is important to programs that interact with users via the World Wide Web. These applications include Web servers and Web-based E-commerce applications such as Amazon and eBay. Often the information displayed by these programs must be formatted using HTML tables.

HTML tables are quite simple. They consist of rows of cells where each cell holds a unit of information referred to as table data. The information comprising the table is marked with HTML tags as shown in Table 11-3.

| Tag | Description |
|---|---|
| `<table>` | Marks the beginning of the table |
| `</table>` | Marks the end of the table |
| `<tr>` | Marks the beginning of a row in the table |
| `</tr>` | Marks the end of a row in the table |
| `<td>` | Marks the beginning of data in a single cell of the table |
| `</td>` | Marks the end of data in a single cell of the table |
| `<th>` | Marks the beginning of the header for a single column of the table |
| `</th>` | Marks the end of the header for a single column of the table |

The `<table>` tag normally causes a browser to display tables with no borders. To display tables with borders, the `border` attribute can be used. For example, the data table shown in Table 11-4 can be displayed using the following HTML markup, identified here as the contents of a file named `table.html`. The file can be found on the book's companion website.

| Name | Address | Phone |
|---|---|---|
| Mike Sane | 1215 Mills St | 630-555-1293 |
| Natasha Upenski | 513 Briarcliff Ln | 412-555-1004 |

```
Contents of table.html
<table border = "1">
<tr>
    <th>Name</th>
    <th>Address</th>
    <th>Phone</th>
</tr>
<tr>
    <td>Mike Sane</td>
    <td>1215 Mills St</td>
    <td>630-728-1293</td>
</tr>
<tr>
    <td>Natasha Upenski</td>
    <td>513 Briarcliff Ln</td>
    <td>412-672-1004</td>
</tr>
</table>
```

If you use Microsoft Windows, you can display this table in your browser by double-clicking on the file table.html in Windows Explorer, or by using Open in the File menu of your browser.

Let's write a program that converts a two-dimensional array of strings into an HTML table capable of being displayed in a Web browser. The centerpiece of our program is an HTMLTable class with two member variables

```cpp
vector<string> headers;
vector<vector<string> > rows;
```

that represent the headers and the rows of the table. The headers constitute a single vector of strings, while the rows of the table are represented by a vector of vectors. Note the blank character between the closing > > characters at the end of the definition of a vector of vectors: it is needed to avoid confusion with the >> operator. The HTMLTable class has a member function setHeaders() for setting the headers and a member function addRow() for adding rows to the table. The class also has an overloaded stream output operator

```cpp
ostream & operator <<(ostream &out, HTMLTable hTable);
```

that is used to convert the table data stored in the headers and rows vectors into HTML markup and write that markup onto an output stream. If the stream receiving the markup is a file, you can open the file in a browser for viewing. Alternatively, if your system has established a default browser for opening files with an .html extension, you can use the C++ library function

```cpp
system("file_location.html");
```

to make the operating system open the HTML file using the default browser. This, of course, assumes that the HTML markup is stored in a file named "file_location.html."

We learned in this chapter that a derived class object can be used wherever a base class object is expected. We use this fact to allow for more flexibility in the data that is passed as parameters to functions. We build this flexibility into an overloaded stream output operator and into a convert constructor for a class derived from the STL vector class. The overloaded stream output operator is able to write the standard output object cout because cout is an ostream object. It is also able to write to an ofstream object because ofstream inherits from ostream.

C++ programmers often face a dilemma: Although vectors are preferable to arrays in many ways, arrays are more convenient to initialize. The solution we adopt is to use vectors as parameters to functions, but use arrays for initialization. To bridge the gap, we write a stringVector class that has a convert constructor that takes an array of strings as parameter. Because StringVector derives from a vector of string, it can be used wherever a vector of string is expected. At the same time, its convert constructor allows for the use of arrays of strings, as shown in lines 91–100 of Program 11-22.

### Program 11-22

```cpp
// This program demonstrates the use of classes
// to put tabular data on the World Wide Web.
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
using namespace std;

// This is a convenience class used to convert
// an array of strings into a vector of strings.
// The array of strings must be (sentinel)-terminated
// by a string of length 0.

class StringVector : public vector<string>
{
public:
    StringVector(string s[])
    {
        int k = 0;
        while (s[k].length() != 0)
        {
            this->push_back(s[k]);
            k++;
        }
    }
};

// This class allows a 2-dimensional table expressed as
// a vectors of vector of strings to be transformed into
// HTML form.

class HTMLTable
{
private:
    vector<string> headers;
    vector<vector<string> > rows;
    // Helper method for writing an HTML row in a table
    void writeRow(ostream &out, string tag, vector<string> row);
public:
    // Set headers for the table columns
    void setHeaders(const vector<string> &headers)
    { this->headers = headers; }
    // Add rows to the table
    void addRow(const vector<string> &row)
    { rows.push_back(row); }
    // Write the table into HTML form onto an output stream
    friend ostream & operator<<(ostream & out, HTMLTable htmlTable);
};
```
