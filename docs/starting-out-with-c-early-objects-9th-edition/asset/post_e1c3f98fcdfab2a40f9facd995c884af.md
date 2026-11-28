
## Passing Files to Functions

As mentioned previously, reference parameters should always be used when a file stream object is passed to a function. Program 6-26 illustrates how to pass a file to a function. The weather.dat file used by the program contains the following seven values: 72 83 71 69 75 77 70. It can be found in the Chapter 6 programs folder on the book's companion website.

```cpp
// This program reads a set of daily high temperatures from a file
// and displays them. It demonstrates how to pass a file to a
// function. The function argument, which is a file stream object,
// must be passed by reference.
#include <iostream>
#include <fstream>
using namespace std;

void readFile(ifstream&); // Function prototype

int main()
{
   ifstream inputFile;

   inputFile.open("weather.dat");
   if (inputFile.fail())
      cout << "Error opening data file.\n";
   else
   {
      readFile(inputFile);
      inputFile.close();
   }
   return 0;
}

//**************************************************************
// Definition of function readFile *
// This function reads and displays the contents of the *
// input file whose file stream object is passed to it. *
//**************************************************************
void readFile(ifstream &someFile)
{
   int temperature;

   while (someFile >> temperature)
      cout << temperature << " ";
   cout << endl;
}
```

**Program Output**
72 83 71 69 75 77 70

It is also possible to pass an opened file to a function and have it read just part of the file each time it is called. Program 6-27 provides an example. Each time the readData function is called, it reads the next line of the file. It stores the input data in reference parameters so that the main function will be able to see and use this data. The rainfall.dat file that Program 6-27 reads from can be found, along with the source code for all the chapter programs, in the Chapter 6 programs file on the book's companion website.

## Program 6-27

```cpp
// This program displays a table of July rainfall totals for several
// American cities. It calls a function to read the data from a file
// one line at a time. The data values are stored in reference
// parameters so they can be seen and used by the main function.
#include <iostream>
#include <string>
#include <fstream>
#include <iomanip>
using namespace std;

// Function prototype
bool readData(ifstream &someFile, string &city, double &rain);

int main()
{
   ifstream inputFile;
   string city;
   double inchesOfRain;

   // Display table headings
   cout << "July Rainfall Totals for Selected Cities \n\n";
   cout << " City        Inches \n";
   cout << " __________   _____ \n";

   // Open the data file
   inputFile.open("rainfall.dat");
   if (inputFile.fail())
   {
      cout << "Error opening data file.\n";
   }
   else
   { // Call the readData function
      // Execute the loop as long as it found and read data
      while (readData(inputFile, city, inchesOfRain) == true)
      {
         cout << setw(11) << left << city;
         cout << fixed << showpoint << setprecision(2)
         << inchesOfRain << endl;
      }
      inputFile.close();
   }
   return 0;
}

/********************************************************************
 * readData *
 * Each time it is called this function reads the next *
 * one line of data from the input file passed to it. *
 * It stores the input data in reference variables. *
 * Then, if it read data, it returns true. If there was *
 * no more data in the file to read, it returns false. *
 ********************************************************************/
bool readData(ifstream &someFile, string &city, double &rain)
{
   bool foundData = someFile >> city >> rain;
   return foundData;
}
```

## Program Output

July Rainfall Totals for Selected Cities

| City | Inches |
|---|---|
| Chicago | 3.70 |
| Tampa | 6.49 |
| Houston | 3.80 |

## Checkpoint

- 6.19 What kinds of values may be specified as default arguments?

- 6.20 Write the prototype and header for a function called compute that has three parameters: an int, a double, and a long (not necessarily in that order). The int parameter should have a default argument of 5, and the long parameter should have a default argument of 65536. The double parameter should not have a default argument.

- 6.21 Write the prototype and header for a function called calculate that has three parameters: an int, a reference to a double, and a long (not necessarily in that order.) The int parameter should have the default argument 47.

- 6.22 What is the output of the following program?

```cpp
#include <iostream>
using namespace std;
void test(int = 2, int = 4, int = 6);
int main()
{
    test();
    test(6);
    test(3, 9);
    test(1, 5, 7);
    return 0;
}

void test (int first, int second, int third)
{
    first += 3;
    second += 6;
    third += 9;
    cout << first << " " << second << " " << third << endl;
}
```

## 6.23 The following program asks the user to enter two numbers. What is the output of the program if the user enters 12 and 14?

```cpp
#include <iostream>
using namespace std;

void func1(int &, int &);
void func2(int &, int &, int &);
void func3(int, int, int);

int main()
{
    int x = 0, y = 0, z = 0;
    cout << x << " " << y << " " << z << endl;
    func1(x, y);
    cout << x << " " << y << " " << z << endl;
    func2(x, y, z);
    cout << x << " " << y << " " << z << endl;
    func3(x, y, z);
    cout << x << " " << y << " " << z << endl;
    return 0;
}

void func1(int &a, int &b)
{  cout << "Enter two numbers: ";
    cin >> a >> b;
}

void func2(int &a, int &b, int &c)
{  b++;
    c--;
    a = b + c;
}

void func3(int a, int b, int c)
{  a = b - c;
}
```

## 6.14 Overloading Functions

CONCEPT: Two or more functions may have the same name, as long as their parameter lists are different.

Sometimes you will create two or more functions that perform the same operation but use a different set of parameters, or parameters of different data types. For instance, in Program 6-12 there is a square function that uses a double parameter. But suppose you also wanted a square function that works exclusively with integers and accepts an int as its argument. Both functions would do the same thing: return the square of their argument. The only difference is the data type involved in the operation. If you were to use both of these functions in the same program, you could assign a unique name to each function. For example, one might be named squareInt and the other one named squareDouble. C++, however, allows you to overload function names. That means you may assign the same name to multiple functions as long as their parameter lists are different. Program 6-28 illustrates this.

## Program 6-28

```cpp
// This program uses overloaded functions.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
int square(int);
double square(double);

int main()
{
   int userInt;
   double userReal;

   // Get an int and a double
   cout << "Enter an integer and a floating-point value: ";
   cin >> userInt >> userReal;

   // Display their squares
   cout << "Here are their squares: ";
   cout << fixed << showpoint << setprecision(2);
   cout << square(userInt) << " and " << square(userReal) << endl;
   return 0;
}
/************************************************
*     overloaded function square                *
* This function returns the square of the value *
* passed into its int parameter.                *
************************************************/
int square(int number)
{
   return number * number;
}
```

## Program 6-28 (continued)

```cpp
/****************************************************************
* overloaded function square
* This function returns the square of the value
* passed into its double parameter.
****************************************************************/
double square(double number)
{
   return number * number;
}
```

## Program Output with Example Input Shown in Bold

Enter an integer and a floating-point value: **12 4.2**[Enter]
Here are their squares: 144 and 17.64

Here are the headers for the square functions used in Program 6-28:

```cpp
int square(int number)
double square(double number)
```

In C++, each function has a signature. The _function signature_ is the name of the function and the data types of the function's parameters in the proper order. The square functions in Program 6-28 would have the following signatures:

```cpp
square(int)
square(double)
```

When an overloaded function is called, C++ uses the function signature to distinguish it from other functions with the same name. In Program 6-28, when an int argument is passed to square, the version of the function that has an int parameter is called. Likewise, when a double argument is passed to square, the version with a double parameter is called.

Note that the function's return value is not part of the signature. The following functions could _not_ be used in the same program because their parameter lists aren't different.

```cpp
int square(int number)
{
   return number * number;
}
double square(int number) // Wrong! Parameter lists must differ
{
   return number * number;
}
```

Overloading is also convenient when there are similar functions that use a different number of parameters. For example, consider a program with functions that return the sum of integers. One returns the sum of two integers, another returns the sum of three integers, and yet another returns the sum of four integers. Here are their function headers:

```cpp
int sum(int num1, int num2)
int sum(int num1, int num2, int num3)
int sum(int num1, int num2, int num3, int num4)
```
