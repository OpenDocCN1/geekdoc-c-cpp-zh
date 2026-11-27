
// This program uses the >> operator to read rectangle dimensions
// from a file. It demonstrates that, as with cin, more than one
// value can be read from a file with a single statement.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    ifstream inFile;
    int length, width;

    inFile.open("dimensions.txt");

    cout << "Reading dimensions of 4 rectangles from the file.\n\n";

    // Process rectangle 1
    inFile >> length >> width;
    cout << "Area of rectangle 1: " << (length * width) << endl;

    // Process rectangle 2
    inFile >> length >> width;
    cout << "Area of rectangle 2: " << (length * width) << endl;

    // Process rectangle 3
    inFile >> length >> width;
    cout << "Area of rectangle 3: " << (length * width) << endl;

    // Process rectangle 4
    inFile >> length >> width;
    cout << "Area of rectangle 4: " << (length * width) << endl;

    // Close the file
    inFile.close();

    cout << "Done\n";
    return 0;
}

## Program Output with Example Input Shown in Bold

```
Reading dimensions of 4 rectangles from the file.

Area of rectangle 1: 20
Area of rectangle 2: 35
Area of rectangle 3: 120
Area of rectangle 4: 24

Done
```

## Step 5: Close the file.

The opposite of opening a file is closing it. You have probably noticed that in Programs 3-32 through 3-35 the files were closed once the program was finished using them. Although a program's files are automatically closed when the program shuts down, it is a good practice to close them yourself. There are two reasons a program should close files when it is finished using them:

- Most operating systems temporarily store information in a file buffer before it is written to a file. A file buffer is a small section of memory that is used to hold information that is first written to, then read from, a file. When the buffer is filled, all information stored there is written to the file. This technique improves the system's performance. Closing a file causes any information left in the buffer to be written to the file. This means that the information will be in the file if you need to read it later in the same program.

- Some operating systems limit the number of files that may be open at one time. When a program no longer needs a file, it is no longer being used, but it still uses more of the operating system's resources than necessary.

Calling the file stream object's close function closes a file. Here is an example:

```
outFile.close();
```

## Checkpoint

- 3.32 What header file must be included in a program to use files?
- 3.33 What is the difference between a file stream object with the data type `ifstream` and one with the data type `ofstream`?

- 3.34 Which program statement links a file stream object with an actual disk file?
- 3.35 Assuming dataFile is an ofstream object associated with a disk file named payroll.dat, which of the following statements would write the value of the salary variable to the file?

- A) cout << salary;
- B) ofstream << salary;
- C) dataFile << salary;
- D) payroll.dat << salary;

## 3.13 Focus on Debugging: Hand Tracing a Program

Hand tracing is a debugging process where you pretend that you are the computer executing a program. You step through each of the program's statements, one by one. As you look at a statement, you record the contents that each variable will have after the statement executes. This process is often helpful in finding mathematical mistakes and other logic errors.

To hand trace a program you construct a chart with a column for each variable. The rows in the chart correspond to the lines in the program. For each line of code in the program, you record in the hand trace chart the value of each variable after that line executes. Notice that the hand trace chart has a column for each variable and a row for each line of code in function main.

Program 3-35 (with hand trace chart empty)

// This program asks for three numbers, then displays
// their average. It contains a bug. Can you find it?
#include <iostream>
using namespace std;

int main()
{
    double num1, num2, num3, avg;

    cout << "Enter the first number: ";
    cin >> num1;
    cout << "Enter the second number: ";
    cin >> num2;
    cout << "Enter the third number: ";
    cin >> num3;
    avg = num1 + num2 + num3 / 3;
    cout << "The average is " << avg << endl;
    return 0;
}

| num1 | num2 | num3 | avg |
| --- | --- | --- | --- |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

## Program Output with Example Input Shown in Bold

Enter the first number: 10[Enter]
Enter the second number: 20[Enter]
Enter the third number: 30[Enter]
The average is 20

Notice that the program runs, but it displays an incorrect average. The correct average of 10, 20 and 30 is 20, not 40. To find the error we will hand trace the program.

To hand trace a program, you step through each statement, observe the operation that is taking place, and then record the contents of the variables after the statement executes. After the variable trace is complete, the chart will appear as follows. We have written question marks in the chart where we do not yet know the contents of a variable.

// This program asks for three numbers, then displays
// their average. It contains a bug. Can you find it?
// Filename: workspace.cpp
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, num3, avg;

   cout << "Enter the first number: ";
   cin >> num1;
   cout << "Enter the second number: ";
   cin >> num2;
   cout << "Enter the third number: ";
   cin >> num3;

   avg = num1 + num2 + num3 / 3;

   cout << "The average is " << avg << endl;

   return 0;
}

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| 7 | 7 | 7 | 7 |
| 2 | 7 | 7 | 7 |
| 10 | 7 | 7 | 7 |
| 10 | 7 | 7 | 7 |
| 10 | 20 | 7 | 7 |
| 10 | 20 | 7 | 7 |
| 10 | 20 | 30 | 7 |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

Do you see the error? By examining the statement on line 16 that computes the average, we find a mistake. The division operation takes place before the addition operation, so we must rewrite that statement as

```
avg = num1 + num2 + num3 / 3;
```

Hand tracing is a simple process that focuses your attention on each statement in a program. Often this helps you locate errors that are not obvious.

## 3.14 Green Fields Landscaping Case Study—Part 1

### Problem Statement

One of the services provided by Green Fields Landscaping is the sale and delivery of mulch, which is measured and priced by the cubic yard. You have been asked to create a program that will determine the number of cubic yards of mulch that the customer needs and the total price.

### Program Design

### Program Steps

The program must carry out the following general steps (This list of steps is sometimes called General Pseudocode):

- 1. Set the price for a cubic yard of mulch
- 2. Ask the user to input the number of square feet to be covered and the depth of the mulch to be spread over this area.
- 3. Calculate the number of cubic feet of mulch needed.
- 4. Calculate the number of cubic yards of mulch needed.
- 5. Calculate the total price for the mulch.
- 6. Display the results.

### Variables whose values will be input

- double squareFeet // square feet of land to be covered
- double depth // how many inches deep the mulch is to be spread
- double pricePerCubicYard

### Variables whose values will be output

- double cubicFeet // number of cubic yards of mulch needed
- double cubicYards // the cubic yards
- double totalPrice // total price for all the cubic yards ordered

### Program Constants

- double PRICE_PER_CUBIC_YARD // the price for 1 delivered cubic yard of mulch

### Additional Variables

```
double cubicFeet; // number of cubic feet of mulch needed
```

### Detailed Pseudocode (including actual variable names and needed calculations)

```
PRICE_PER_CUBIC_YARD = 22.00 // with proper
// data type
depth = depth / 12 // with proper
// data type
cubicFeet = length * width * depth
cubicYards = cubicFeet / 27
totalPrice = cubicYards * PRICE_PER_CUBIC_YARD
Display cubicFeet, PRICE_PER_CUBIC_YARD, and totalPrice
```

### The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 3-37.

### Program 3-37

```
// Program used by Green Fields Landscaping to determine the number of
// cubic yards of mulch a customer needs and its price.
#include <iostream>
#include <iomanip>
using namespace std;
const double PRICE_PER_CUBIC_YARD = 22.00;
int main()
{
   double squareFeet; // Square feet of land to be covered
   int depth; // Inches deep the mulch is to be spread
   double cubicFeet; // Number of cubic feet of mulch needed
   double cubicYards; // Number of cubic yards of mulch needed
   double totalPrice; // Total price for all the cubic yards ordered
   // Get inputs
   cout << "Number of square feet to be covered with mulch: ";
   cin >> squareFeet;
   cout << "Depth of mulch in inches deep: ";
   cin >> depth;
