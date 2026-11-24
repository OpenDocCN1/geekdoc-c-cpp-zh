# Problem-Solving Case Study

Here is the program:

```
//********************************************************
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a
// base value for each reading. A value relative to the base is
// calculated and printed. The program ends by printing the
// highest reading and the lowest reading.
//********************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
int main()
{
   // Declare variables
   float baseValue; // First reading
   float current; // Input during each iteration
   float relative; // Current minus base value
   float high; // Highest value input
   float highRelative; // Highest minus base value
   float low; // Lowest value input
   float lowRelative; // Low minus base value
   float highNumber; // Sequence number of high
   int lowNumber; // Sequence number of low
   int readingNumber; // Sequence number of current reading
   // Declare and open input file
   ifstream inData; // Input file of readings
   inData.open("acoustic.dat"); // Did input file open correctly?
   if ( !inData )
   cout << "Can't open input file." << endl; // Terminate program
   return 1;
}
// Initialize variables and output
readingNumber = 1;
relative = 0.0;
cout << setw(14) << "Reading Number" << setw(15)
<< "Actual Reading" << setw(18) << "Relative Reading"
<< endl;
inData >> baseValue; // Input base value
```