number of seats in a row is stored in global constants, rather than being passed to the functions.

# Program B-21

```
```c
// This program stores and displays theater seat prices.
// It demonstrates how to pass a 3-dimensional array to a function.
// The data is read in from a file.
// *****************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

const int ROW_SECTIONS = 3,
ROWS_PER_SECTION = 5,
SEATS_IN_ROW = 6;

typedef double seatPrices[ROW_SECTIONS][ROWS_PER_SECTION][SEATS_IN_ROW];

// Function prototypes
void fillArray(seatPrices);
void showArray(seatPrices);

int main()
{
// Define 3-D array to hold seat prices
double seatPrices[ROW_SECTIONS][ROWS_PER_SECTION][SEATS_IN_ROW];

fillArray(seatPrices);
showArray(seatPrices);
return 0;
}

//****************************************************************
// fillArray
// * This function receives the address of a 3-D array *
// * and fills it with data read in from a file. *
// ****************************************************************/
void fillArray(seatPrices array)
{
ifstream dataIn;
dataIn.open("seats.dat");
}
```
```