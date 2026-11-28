# Program 9-6 (continued)

```
/********************************************************************
 * main
 ********************************************************************/
int main()
{
 const int SIZE = 6;

 // Create and initialize the array of Inventory objects
 Inventory silverware[SIZE] = { Inventory("S15", "soup spoon", 2.35),
 Inventory("S12", "teaspoon", 2.19),
 Inventory("F15", "dinner fork", 3.19),
 Inventory("F09", "salad fork", 2.25),
 Inventory("K33", "knife", 2.35),
 Inventory("K41", "steak knife", 4.15) };

 // Display the inventory
 cout << "Here is the original data\n";
 displayInventory(silverware, SIZE);

 // Sort the objects by their itemCode
 bubbleSort(silverware, SIZE);

 // Display the inventory again
 cout << "\nHere is the sorted data\n";
 displayInventory(silverware, SIZE);

 return 0;
} // End main

/********************************************************************
 * displayInventory
 * This function displays the entire array.
 ********************************************************************/
void displayInventory(const Inventory object[], int size)
{
 for (int index = 0; index < size; index++)
 {
 cout << setw(5) << left << object[index].getCode()
 << setw(13) << left << object[index].getDescription()
 << "$" << right << object[index].getPrice() << endl;
 }
} // End displayInventory

/********************************************************************
 * bubbleSort
 * This function performs a bubble sort on Inventory
 * objects, arranging them in ascending itemCode order.
 ********************************************************************/
void bubbleSort(Inventory array[], int size)
{
 Inventory temp; // Holds an Inventory object
 bool swap;
```