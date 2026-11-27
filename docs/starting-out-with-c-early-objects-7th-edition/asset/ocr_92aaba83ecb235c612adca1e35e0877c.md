```
// This program uses a loop to read and display all of the numbers in
// a file. The >> operator returns a value that is used to control the loop.
// Mithun Gowran
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    int num; // To hold a number
    ifstream inputFile; // File stream object

    // Open the file
    inputFile.open("numbers.dat"); // Open the file

    if (inputFile)
    {
        // Read all the numbers from the file and
        // display them.
        while (inputFile >> num)
        {
            cout << num << endl; // Display the number
        }

        // Close the file.
        inputFile.close();
    }
    else
        cout << "Error opening file.\n";

    return 0;
}

Program Output
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
```

# 5.10 Focus on Software Engineering: Deciding Which Loop to Use

CONCEPT: Although most repetitive algorithms can be written with any of the three types of loops, each works best in different situations.

Each of C++'s three loops are ideal to use in different situations. Here's a short summary of when each loop should be used.

# The while Loop

The while loop is a pretest loop. It is ideal in situations where you do not want the loop to iterate if the test condition is false from the beginning. For example, validating input that has been read and reading lists of data terminated by a sentinel value are good applications of the while