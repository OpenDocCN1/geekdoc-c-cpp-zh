# Reading Numeric Data From a Text File

Remember that when data is stored in a text file, it is encoded as text, using a scheme such as ASCII or Unicode. Even if the file contains numbers, those numbers are stored in the file as a series of characters. For example, suppose a text file contains numeric data, such as that shown in Figure 5-17. The numbers that you see displayed in the figure are stored in the file as the strings “10,” “20,” and “30”. Fortunately, you can use the >> operator to read data such as this from a text file, into a numeric variable, and the >> operator will automatically convert the data to a numeric data type. Program 5-20 shows an example. It opens the file shown in Figure 5-23, reads the three numbers from the file into int variables, and calculates their sum.

# Figure 5-23

![](bbox=[0.32, 0.33, 0.68, 0.48])

# Program 5-20

```
// This program reads numbers from a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inFile;
   int value1, value2, value3, sum;

   // Open the file.
   inFile.open("NumericData.txt");

   // Read the three numbers from the file.
   inFile >> value1;
   inFile >> value2;
   inFile >> value3;

   // Close the file.
   inFile.close();

   (program continues)
```