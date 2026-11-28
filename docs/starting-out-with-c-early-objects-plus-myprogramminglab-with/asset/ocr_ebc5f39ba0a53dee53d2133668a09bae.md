+   12.12 itoa(127, strValue, 10);
+   12.13 Tom Talbert Tried Trains
+   Dom Dalbert Dried Drains

# Chapter 13

+   13.1 istream, istringstream, and ifstream
+   13.2 ostream, ostringstream, and ofstream
+   13.3 To specify a file open mode.
+   13.4 Closing the file sooner than later frees up operating system resources and prevents loss of data written to the file in the event of an abnormal termination.
+   13.5 ios::app
+   13.6 ios::trunc
+   13.7 A new file of the given name is created and opened for output.
+   13.8 The contents of the file are discarded and the file is opened for output.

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