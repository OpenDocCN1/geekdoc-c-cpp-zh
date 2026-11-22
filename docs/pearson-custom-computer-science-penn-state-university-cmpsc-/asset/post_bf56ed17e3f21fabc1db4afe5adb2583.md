
## Figure 25

![](img/ea048bc65e8ee21d98a0fbb890f80641_285_0.png)

## Program 22

```
// This program reads data from a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   int number;

   // Open the file.
   inputFile.open("ListOfNumbers.txt");

   // Read the numbers from the file and
   // display them.
   while (inputFile >> number)
      cout << number << endl;

   // Close the file.
   inputFile.close();
   return 0;
}
```

## Program Output

100
200
300
400
500
600
700

Take a closer look at line 16:

```
while (inputFile >> number)
```

Notice that the statement that extracts data from the file is used as the Boolean expression in the while loop. It works like this:

- The expression `inputFile >> number` executes.
- If an item is successfully read from the file, the item is stored in the `number` variable, and the expression returns `true` to indicate that it succeeded. In that case, the statement in line 18 executes and the loop repeats.
- If there are no more items to read from the file, the expression `inputFile >> number` returns `false`, indicating that it did not read a value. In that case, the loop terminates.

Because the value returned from the >> operator controls the loop, it will read items from the file until the end of the file has been reached.

## Testing for File Open Errors

Under certain circumstances, the open member function will not work. For example, the following code will fail if the file info.txt does not exist:

```
ifstream inputFile;
inputFile.open("info.txt");
```

There is a way to determine whether the open member function successfully opened the file. After you call the open member function, you can test the file stream object as if it were a Boolean expression. Program 23 shows an example.

## Program 23

```
// This program tests for file open errors.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   int number;

   // Open the file.
   inputFile.open("BadListOfNumbers.txt");

   // If the file successfully opened, process it.
   if (inputFile)
   {
      // Read the numbers from the file and
      // display them.
      while (inputFile >> number)
      {
         cout << number << endl;
      }
   }
(program continues)
```

## Program 23 (continued)

```
24 // Close the file.
25 inputFile.close();
26 }
27 else
28 {
29 // Display an error message.
30 cout << "Error opening the file.\n";
31 }
32 return 0;
33 }
```

## Program Output (Assume BadListOfNumbers.txt does not exist)

Error opening the file.

Let's take a closer look at certain parts of the code. Line 12 calls the inputFile object's open member function to open the file ListOfNumbers.txt. Then the if statement in line 15 tests the value of the inputFile object as if it were a Boolean expression. When tested this way, the inputFile object will give a true value if the file was successfully opened. Otherwise it will give a false value. The example output shows this program will display an error message if it could not open the file.

Another way to detect a failed attempt to open a file is with the fail member function, as shown in the following code:

```
ifstream inputFile;
inputFile.open("customers.txt");
if (inputFile.fail())
{
    cout << "Error opening file.\n";
}
else
{
    // Process the file.
}
```

The fail member function returns true when an attempted file operation is unsuccessful. When using file I/O, you should always test the file stream object to make sure the file was opened successfully. If the file could not be opened, the user should be informed and appropriate action taken by the program.

## Letting the User Specify a Filename

In each of the previous examples, the name of the file that is opened is hard-coded as a string literal into the program. In many cases, you will want the user to specify the name of a file for the program to open. In C++ 11, you can pass a string object as an argument to a file stream object's open member function. Program 24 shows an example. This is a modified version of Program 23. This version prompts the user to enter the name of the file. In line 15, the name that the user enters is stored in a string object named filename. In line 18, the filename object is passed as an argument to the open function.

## Program 24

```
// This program lets the user enter a filename.
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   string filename;
   int number;

   // Get the filename from the user.
   cout << "Enter the filename: ";
   cin >> filename;

   // Open the file.
   inputFile.open(filename);

   // If the file successfully opened, process it.
   if (inputFile)
   {
      // Read the numbers from the file and
      // display them.
      while (inputFile >> number)
         cout << number << endl;

      // Close the file.
      inputFile.close();
   }
   else
   {
      // Display an error message.
      cout << "Error opening the file.\n";
   }

   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter the filename: ListOfNumbers.txt [Enter]
100
200
300
400
500
600
700

## Using the c_str Member Function in Older Versions of C++

In older versions of the C++ language (prior to C++ 11), a file stream object's open member function will not accept a string object as an argument. The open member function requires that you pass the name of the file as a null-terminated string, which is also known as a C-string. String literals are stored in memory as null-terminated C-strings, but string objects are not.

Fortunately, string objects have a member function named c_str that returns the contents of the object formatted as a null-terminated C-string. Here is the general format of how you call the function:

```
stringObject.c_str()
```

In the general format, stringObject is the name of a string object. The c_str function returns the string that is stored in stringObject as a null-terminated C-string.

For example, line 18 in Program 24 could be rewritten in the following manner to make the program compatible with an older version of C++:

```
inputFile.open(filename.c_str());
```

In this version of the statement, the value that is returned from filename.c_str() is passed as an argument to the open function.

## Checkpoint

- 16 What is an output file? What is an input file?
- 17 What three steps must be taken when a file is used by a program?
- 18 What is the difference between a text file and a binary file?
- 19 What is the difference between sequential access and random access?
- 20 What type of file stream object do you create if you want to write data to a file?
- 21 What type of file stream object do you create if you want to read data from a file?
- 22 Write a short program that uses a for loop to write the numbers 1 through 10 to a file.
- 23 Write a short program that opens the file created by the program you wrote for Checkpoint 22, reads all of the numbers from the file, and displays them.

## Optional Topics: Breaking and Continuing a Loop

CONCEPT: The break statement causes a loop to terminate early. The continue statement causes a loop to stop its current iteration and begin the next one.

> WARNING! Use the break and continue statements with great caution. Because they bypass the normal condition that controls the loop's iterations, these statements make code difficult to understand and debug. For this reason, you should avoid using break and continue whenever possible. However, because they are part of the C++ language, we discuss them briefly in this section.

Sometimes it's necessary to stop a loop before it goes through all its iterations. The break statement can also be placed inside a loop. When it is encountered, the loop stops, and the program jumps to the statement immediately following the loop.

The while loop in the following program segment appears to execute 10 times, but the break statement causes it to stop after the fifth iteration.

```
int count = 0;
while (count++ < 10)
{
    cout << count << endl;
    if (count == 5)
        break;
}
```

Program 25 uses the break statement to interrupt a for loop. The program asks the user for a number and then displays the value of that number raised to the powers of 0 through 10. The user can stop the loop at any time by entering Q.

## Program 25

```
// This program raises the user's number to the powers
// of 0 through 10.
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
    double value;
    char choice;

    cout << "Enter a number: ";
    cin >> value;
    cout << "This program will raise " << value;
    cout << " to the powers of 0 through 10.\n";
    for (int count = 0; count <= 10; count++)
    {
        cout << value << " raised to the power ";
        cout << count << " is " << pow(value, count);
        cout << "\nEnter Q to quit or any other key ";
        cout << "to continue. ";
        cin >> choice;
        if (choice == 'Q' || choice == 'q')
            break;
    }
    return 0;
}
```

(program output continues)
