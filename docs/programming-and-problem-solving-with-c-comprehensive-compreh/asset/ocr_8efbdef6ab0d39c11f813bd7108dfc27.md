```
if current > preceding
    if preceding < low
        Set low to preceding
        Set lowNumber to readingNumber - 1
        Set lowRelative to precedingRelative
```

Here's the new version of the program:

```
// ********** program
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a base
// value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// lowest dip in the readings, where a dip is defined as a reading
// followed by a higher reading
// ****************************************************************

#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;

int main()
{
// Declare variables
    float baseValue;        // First reading
    float preceding;        // Reading preceding current
    float precedingRelative;// Relative preceding current
    float current;          // Input during each iteration
    float relative;         // Current minus base value
    float high;             // Highest value input
    float highRelative;     // High minus base value
    float low;              // Lowest dip in the readings
    float lowRelative;      // Relative value of low
    int highNumber;         // Sequence number of high
    int lowNumber;          // Sequence number of lowest dip
    int readingNumber;      // Sequence number of current reading

// Declare and open input file
    ifstream inData;        // Input file of readings
    inData.open("acoustic.dat");  // Did input file open correctly?
    if ( !inData )
    {   // no
        cout << "Can't open input file." << endl;
        return 1;           // Terminate program
    }
```