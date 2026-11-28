beginning of the file. If the file does not exist, it is created (unless the ios::nocreate is also used).

Programs 13-17, 13-18, and 13-19 demonstrate many of the techniques we have discussed. Program 13-17 sets up a file with five blank inventory records. Each record is a structure with members for holding a part description, quantity on hand, and price. Program 13-18 displays the contents of the file on the screen. Program 13-19 opens the file in both input and output modes and allows the user to change the contents of a specific record.

# Program 13-17

```
// This program sets up a file of blank inventory records.
#include <iostream>
#include <fstream>
using namespace std;

const int DESC_SIZE = 31, NUM_RECORDS = 5;
// Declaration of Invtry structure.
struct Invtry
{
   char desc[DESC_SIZE];
   int qty;
   double price;
};

int main()
{
   // Variables needed to write the file
   Invtry record = { "", 0, 0.0 };

   // Create file object and open file
   fstream inventory("invtry.dat", ios::out | ios::binary);
   if (!inventory)
   {
      cout << "Error opening file.";
      return 0;
   }

   // Now write the blank records
   for (int count = 0; count < NUM_RECORDS; count++)
   {
      cout << "Now writing record " << count << endl;
      inventory.write(reinterpret_cast<char *>(&record),
                      sizeof(record));
   }

   // Close the file
   inventory.close();
   return 0;
}
```