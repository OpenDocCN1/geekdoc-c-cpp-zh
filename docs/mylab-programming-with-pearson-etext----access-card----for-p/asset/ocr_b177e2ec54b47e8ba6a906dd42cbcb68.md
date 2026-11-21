```
fout.unsetf(ios::showpos);
fout.setf(ios::left);
fout << "*" << setw(5) << 123 << "*"
<< setw(5) << 123 << "*" << endl;
```

16. What output will be produced when the following line is executed (assuming the line is embedded in a complete and correct program with the proper include directives)?

```
cout << "*" << setw(3) << 12345 << "*" << endl;
```

17. In formatting output, the following flag constants are used with the stream member function setf. What effect does each have?

+   a. ios::fixed
+   b. ios::scientific
+   c. ios::showpoint
+   d. ios::showpos
+   e. ios::right
+   f. ios::left

18. Here is a code segment that reads input from infile.dat and sends output to outfile.dat. What changes are necessary to make the output go to the screen? (The input is still to come from infile.dat.)

```
//Problem for Self Test. Copies three int numbers
//between files.
#include <fstream>
int main()
{
using namespace std;
ifstream instream;
ofstream outstream;
instream.open("infile.dat");
outstream.open("outfile.dat");
int first, second, third;
instream >> first >> second >> third;
outstream << "The sum of the first 3 " << endl
<< "numbers in infile.dat is " << endl
<< (first + second + third) << endl;
instream.close();
outstream.close();
return 0;
}
```