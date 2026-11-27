the techniques we have just discussed The function previously named showValue is renamed getValue(), as it now creates an InventoryItem object and returns it to main. The showValue function now receives part as a constant reference, instead of having it passed by value, as before.

# Program 7-10

```
// This program uses a constant reference parameter.
// It also illustrates how to return an object from a function.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

class InventoryItem
{
   private:
      int partNum; // Part number
      string description; // Item description
      double onHand; // Units on hand
      double price; // Unit price
   public:
      // Default constructor
      InventoryItem(int p, string d, int oh, double cost) // Prototype
      {
         partNum = p; // Get the part number
         description = d; // Get the description
         onHand = oh; // Get the units on hand
         price = cost; // Get the unit cost
      }
      // The following prototype causes
      // compiler errors because they attempt
      // to alter any class member data.
      void setPartNum(int); // Prototype
      void setDescription(string); // Prototype
      void setOnHand(int); // Prototype
      double getPartNum() const
      {
         return partNum;
      }
      double getPrice() const
      {
         return price;
      }
};

// Implementation code for InventoryItem class functions starts here.
void InventoryItem::setPartNum(int p, string d, int oh, double cost)
{
   partNum = p;
   description = d;
   onHand = oh;
   price = cost;
   return price * cost;
```