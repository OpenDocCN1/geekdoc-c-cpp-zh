
## 1.7 Getting Help Online

In addition to the Qt Online Documentation, 17 which includes links to API docs and also to articles and documentation for related Qt products, there are many online resources available to you. Here are a few.

- 1. The Qt Interest Mailing List18 provides a developer community and searchable archives. Searching on a class you are trying to use, or an error message you do not understand, can often give you useful results.

- 2. Qt Developer Network19 has technical articles and tutorials about Qt.

- 3. QtCentre20 is a Web-based online community site devoted to C++ programming using Qt. It puts you in touch with people all over the planet who use Qt and help one another out. There are numerous forums, projects, and FAQ. This site is constantly monitored by key Qt developers who often participate in forum discussions, make announcements, and give useful advice.

- 4. ics.com21 is a training and consulting partner of Nokia, providing on-site consulting and consulting services for people who need Qt expertise. This is a shameless plug, because one of the authors is employed there.

- 5. If you encounter a seemingly intractable error with an error message that is not too long, try pasting it into Google.

17 Qt Online Documentation: http://doc.qt.nokia.com/
18 Qt Mailing Lists: http://lists.qt.nokia.com/
19 Qt Developer Network: http://developer.qt.nokia.com/wiki
20 Qt Centre http://www.qt-centre.org/
21 http://www.ics.com

## 1.8 Strings

When working with string data in C++, you have three choices:

- 1. `const char*`, or C-style strings, which are used mainly when you are interfacing with C libraries, and rarely otherwise. They are a frequent source of runtime errors and should be avoided.

- 2. `string`, from the C++ standard library, which is available everywhere.

- 3. `QString`, which is preferred over STL strings, because it has a richer API and is easier to use. Its implementation supports lazy copy-on-write (or implicit sharing, explained later in Section 11.5) so functions can receive QString arguments and return QStrings by value without paying the penalty of allocating and copying the string's memory each time. Further, QString's built-in support for the Unicode standard22 facilitates internationalization.

### EXAMPLE 1.7 src/generic/stringdemo.cpp

```
#include <string>
#include <iostream>

int main() {
    using namespace std;
    string s1("This "), s2("is a "), s3("string.");
    s1 += s2;
    string s4 = s1 + s3;
    cout << s4 << endl;
    cout << "The length of that string is: ";
    cout << s4.length() << " characters." << endl;
    cout << "Enter a sentence: " << endl;
    getline(cin, s2);
    cout << "Here is your sentence: \n" << s2 << endl;
    cout << "The length of your sentence is: " << s2.length() << endl;
    return 0;
}
```

- 1 Concatenation

- 2 s2 will get the entire line.

Here is the compile and run:

```
src/generic> g++ -Wall stlstringdemo.cpp
src/generic> ./a.out
This is a string.
The length of that string is 17
Enter a sentence:
20 years hard labor
Here is your sentence:
20 years hard labor
The length of your sentence is: 20
src/generic>
```

Observe that we used

```
getline(cin, s2)
```

to extract a string from the standard input stream. The same example, rewritten to use Qt instead of STL, is shown in Example 1.8. It produces the same output.

### EXAMPLE 1.8 src/qstring/qstringdemo.cpp

```
#include <QString>
#include <QTextStream>

QTextStream cout(stdout);
QTextStream cin(stdin);

int main() {
    QString s1("This "), s2("is a "), s3("string.");
    s1 += s2; // concatenation
    QTextStream s4 = s1 + s3;
    cout << s4 << endl;
    cout << "The length of that string is " << s4.length() << endl;
    cout << "Enter a sentence with whitespaces: " << endl;
    s2 = cin.readLine();
    cout << "Here is your sentence: \n" << s2 << endl;
    cout << "The length of your sentence is " << s2.length() << endl;
    return 0;
}
```

- 1 Define QTextStreams that look like C++ standard iostreams.

- 2 not iostream, QTextStream::readLine() !

Observe that, this time, we used

```
s2 = cin.readLine()
```

to extract a QString from the standard input stream.

## 1.9 Streams

Streams are objects used for reading and writing. The Standard Library defines <iostream>. Qt defines <QTextStream> for the equivalent functionality.

You already saw before that iostream defines the three global streams:

- - cin—console input (keyboard)
- - cout—console output (screen)
- - cerr—console error (screen)

Also defined in <iostream> are manipulators, such as flush and endl. Manipulators are implicit calls to functions that can change the state of a stream object in various ways. A manipulator can be added to

- - An output stream to change the way the output data is formatted.
- - An input stream to change the way the input data is interpreted.

Example 1.9 demonstrates the use of manipulators applied to the console output stream.

### EXAMPLE 1.9 src/stdstreams/streamdemo.cpp

```
#include <iostream>

int main() {
    using namespace std;
    int num1(1234), num2(2345);
    cout << oct << num2 << '\t'
         << hex << num2 << '\t'
         << dec << num2
         << endl;
    cout << (num1 < num2) << endl;
    cout << boolalpha
         << (num1 < num2)
         << endl;
    double dub(1357);
    cout << dub << '\t'
         << showpos << dub << '\t'
         << showpoint << dub
         << endl;
    dub = 1234.5678;
    cout << dub << '\t'
         << fixed << dub << '\t'
         << scientific << dub << '\n'
         << noshowpos << dub
         << endl;
}
```

### Output:

```
4451   929   2345
1
true
1357   +1357   +1357.00
+1234.57   +1234.567800   +1.234568e+03
1.234568e+03
```

It is easy to define QTextStreams with the same names as their equivalent iostream counterparts. Because console input and output streams are often used primarily for debugging purposes, Qt provides a global function, qDebug(), that facilitates sending messages to the console (whatever that may be) with a flexible interface demonstrated in Example 1.10.

### EXAMPLE 1.10 src/qstreams/qstreamdemo.cpp

```
#include <QTextStream>
#include <QDebug>

QTextStream cin(stdin);
QTextStream cout(stdout);
QTextStream cerr(stderr);

int main() {
    int num1(1234), num2(2345);
    cout << oct << num2 << '\t'
         << hex << num2 << '\t'
         << dec << num2
         << endl;
    double dub(1357);
    cout << dub << '\t'
         << forcepoint << dub << '\t'
         << forcepoint << dub
         << endl;
    dub = 1234.5678;
    cout << dub << '\t'
         << fixed << dub << '\t'
         << scientific << dub << '\n'
         << noforcepoint << dub
         << endl;
}

qDebug() << "Here is a debug message with " << dub << "in it." ;
qDebug("Here is one with the number %d in it.", num1 ) ;
}
```

### Output:

```
4451 929 2345
1357 +1357 +1357.00
+1234.57 +1234.567800 +1.234568e+03
1.23456e+03
Here is a debug message with 1234.57 in it.
Here is one with the number 1234 in it.
```

The symbols stdin, stdout, and stderr come from the C standard library. Note that QTextStream also provides manipulators, some of which are spelled the same as the ones used in Example 1.9 with iostream.

## 1.10 File Streams

Streams are used for reading from or writing to files, network connections, and strings. One useful feature of streams is that they make it easy to produce strings from mixed types of data. Example 1.11 creates some strings from characters and numerics and writes them to a file.

### EXAMPLE 1.11 src/stl/streams/streams.cpp

```
[ . . . ]
#include <iostream>
#include <ostream>
#include <fstream>

int main() {
    using namespace std;
    ostringstream strbuf;

    int lucky = 7;
    float pi=3.14;
    double e=2.71;
cout << "An in-memory stream" << endl;
strbuf << "Lucky number: " << lucky << endl
<< "pi: " << pi << endl
<< "e: " << e << endl;

string strval = strbuf.str();
cout << strval;

ofstream outf;
outf.open("mydata");
outf << strval;
outf.close();
```

- 1 Convert the stringstream to a string.

- 2 An output file stream.

- 3 Creates (or overwrites) a disk file for output.

After the strings have been written, you have a couple of choices of how to read them. You can use simple input operators to read from the file and, because there is whitespace between records, the insertion operator might look like Example 1.12.

### EXAMPLE 1.12 src/stl/streams/streams.cpp

```
[ . . . . ]

cout << "Read data from the file - watch for errors." << endl;
string newstr;
ifstream inf;
inf.open("mydata");
if (inf) { /* Make sure the file exists before attempting to read.*/
int lucky2;
if (newstr >> lucky2)
if (lucky != lucky2)
cerr << "ERROR! Wrong " << newstr << lucky2 << endl;
else
cout << newstr << " OK" << endl;

float pi2;
inf >> newstr >> pi2;
if (pi2 != pi)
cerr << "ERROR! Wrong " << newstr << pi2 << endl;
else
cout << newstr << " OK" << endl;
```
