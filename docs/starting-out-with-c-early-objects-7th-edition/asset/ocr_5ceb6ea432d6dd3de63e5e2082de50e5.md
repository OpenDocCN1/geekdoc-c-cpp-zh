```
```cpp
// Search for the object
pop = sequentialSearch(SIZE, desiredSku);
// If pop == -1, the code was not found
if (pop == -1)
{
    cout << "That code does not exist in the array\n";
    cout << "The object was found, so use pop to get the"
    // description and price
    cout << "Item: " << inventory[pop].getDescription()
         << " Price: " << inventory[pop].getPrice() << endl;
}
// Does the user want to look up another price?
cout << "Look up another price? (Y/N) ";
cin >> answer;
while (answer == 'Y' || answer == 'y');
return 0;
// End main
/**
 * This function performs a binary search on an array of
 * Inventory objects, using itemSku as the key field.
 * If the desired code is found, its array subscript is
 * returned. Otherwise, -1 is returned.
 * @param inventory(object), int size, string value
 */
int searchInventory(object, int, int, string value);
{
    int index = -1; // Used as a subscript to search array
    bool found = false; // Flag to indicate if the value was found
    while (index < size && !found)
    {
        if (object[index].getSku() == value) // If the value is found
        {
            found = true; // Set the flag
            position = index; // Record the value's subscript
        }
        else
            index++; // Go to the next element
    }
    return position; // Return the position, or -1
} // End search
```
```