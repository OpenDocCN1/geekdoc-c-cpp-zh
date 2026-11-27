```
// This program displays the contents of the inventory file.
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

const int DESC_SIZE = 31;

// Declaration of inventory structure.
struct Inventory
{
    char desc[DESC_SIZE];
    int qty;
    double price;
};

int main()
{
    Inventory record; // To hold an inventory record.
    fstream inventory; // File stream object.

    // Open the file in binary mode.
    inventory.open("Inventory.dat", ios::in | ios::binary);
}
```

```
cout << "Error in opening the file.";
return 0;
}

// Read and display the records.
inventory.read(reinterpret_cast<char *>(&record),
sizeof(record));
while (inventory)
{
    cout << "Description: ";
    cout << record.desc << endl;
    cout << "Quantity: ";
    cout << record.qty << endl;
    cout << "Price: ";
    cout << record.price << endl << endl;
    cout << "Press Enter for next record.\n";
    cin.get();
    inventory.read(reinterpret_cast<char *>(&record),
sizeof(record));
}
inventory.close();
}
```

Note: The screen output of Program 13-22 if
it is run immediately after Program 13-21 sets
up the file of blank records.

# Program Screen Output