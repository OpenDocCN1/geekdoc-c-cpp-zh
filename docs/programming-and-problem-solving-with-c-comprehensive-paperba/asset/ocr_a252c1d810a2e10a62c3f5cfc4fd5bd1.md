# Print blackRows

```
Set loopCount2 to 0
While loopCount2 < 5
Print blackRow
Increment loopCount2
```

```
// **********************************************************
// Chessboard program
// This program prints a chessboard pattern that is built up from
// basic strings of white and black characters.
// **********************************************************

#include <iostream>
#include <string>
using namespace std;

const string BLACK = "********"; // Define a line of a black square
const string WHITE = "        "; // Define a line of a white square

int main ()
{
    string whiteRow; // A row beginning with a white square
    string blackRow; // A row beginning with a black square
    int loopCount; // A loop counter
    int loopCount2; // Second loop counter

    // Create a white-black row by concatenating the basic strings
    whiteRow = WHITE + BLACK + WHITE + BLACK +
               WHITE + BLACK + WHITE + BLACK;

    // Create a black-white row by concatenating the basic strings
    blackRow = BLACK + WHITE + BLACK + WHITE +
               BLACK + WHITE + BLACK + WHITE;

    loopCount = 0;
    while (loopCount < 4)
    {
        // Print four copies of white-black/black-white
        // Print five white-black rows
        loopCount2 = 0;
        while (loopCount2 < 5)
        {
            cout << whiteRow << endl;
            loopCount2++;
        }

        loopCount2 = 0;
        // Print five black-white rows
        while (loopCount2 < 5)
        {
            cout << blackRow << endl;
            loopCount2++;
        }
        loopCount++;
    }

    return 0;
}
```