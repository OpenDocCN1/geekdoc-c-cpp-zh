```
```cpp
// **********************************************************************
// DRIVER for class sorted list of class Entry
// This program tests the constructors and return functions
**********************************************************************
#include <iostream>
#include "SortedList.h"
#include "string"

using namespace std;

int main ()
{
   SortedList list;
   Entry entry1("Sally", "Smith", 12, 20, 0); // Create 1st entry
   if (list.Insert(entry1))
      list.Insert(entry1); // Insert 1st entry
   Entry entry2("Mary", "Beth", "Jones", 10, 30, 0); // Create 2nd entry
   if (list.Insert(entry2))
      list.Insert(entry2); // Insert 2nd entry
   if (list.IsThere(entry2))
      list.Insert(entry2);
   list.Insert(entry2); // Try insert again
   Name name("Susy", "Nell", "Baxter"); // Create name
   TimeOfDay time(8, 30, 0); // Create time
   Entry entry3(name, time); // Test constructor
   if (list.Insert(entry3))
      list.Insert(entry3); // Insert 3rd entry
   list.ResetList(); // Reset position
   while (list.HasNext()) // Output list items
   {
      entry1 = list.GetNextItem();
      cout << entry1.GetNameStr() << " - " << entry1.GetTimeStr() << endl;
   }
   return 0;
}
```
```

Output:
Susy Baxter 08:30:00
Mary Jones 10:30:00
Sally Smith 12:20:00

# # Testing and Debugging

One common error—leaving inaccessible objects on the free store—usually results from either a shallow copy operation or incorrect use of the new operator.