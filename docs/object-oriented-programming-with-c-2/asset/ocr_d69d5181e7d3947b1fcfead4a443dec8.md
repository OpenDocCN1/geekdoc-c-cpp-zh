# Examples of the usage of fseekg() with various from_positions

+   - fin.seekg(0, ios::beg); moves the get pointer to the beginning of the file
+   - fin.seekg(10, ios::beg); moves the get pointer to the 10th byte from the beginning in the file
+   - fin.seekg(0, ios::end); moves the get pointer to the end of the file
+   - fin.seekg(-10, ios::end); moves the get pointer to the 10th byte from the end of the file
+   - fin.seekg(10, ios::cur); moves the get pointer to the 10th byte from the current position of the file
+   - fin.seekg(-10, ios::cur); moves the get pointer to the 10th byte backwards from the current position of the file

Note: Since the byte numbering starts from zero, nth byte actually refers to the byte number n + 1. In the examples, 10th byte refers to the byte number 11 in the file.

The tellg() and tellp() member functions: The ifstream class provides the member function by name tellg(). The purpose of the function is to return the current position of the get pointer in the file. The syntax of its usage is as follows:

```
int position;
position = fin.tellg();
```

and the member function tellp() of ofstream class is to return the current position of the put pointer in the file.

```
int position = fout.tellp();
```

# Program 18.6 To Append Records to the Employee File

```
#include <fstream.h>
#include <iomanip.h>

class emp
{
private:
    int empno;
    char name[20];
    float salary;
public:
    void get()
    {
        cout << "Enter empno, name and salary \n";
        cin >> empno >> name >> salary;
    }

    void display()
    {
        cout << setw(6) << empno << setw(12) << name
             << setw(8) << salary << "\n";
    }
};
```