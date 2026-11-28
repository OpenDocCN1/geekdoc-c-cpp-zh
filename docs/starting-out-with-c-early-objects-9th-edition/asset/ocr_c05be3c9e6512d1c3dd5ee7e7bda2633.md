If showValues tried to call any other InventoryItem functions, a compiler error would occur. Notice that when showValues is modified to have a constant reference parameter, only the function prototypes and headers are changed to include the word const. The body of the showValues function and the call to showValues do not change.

# Returning an Object from a Function

Just as functions can be written to return an int, double, or other data type, they can also be designed to return an object. In fact, you have done this before when you returned a string from a function, since a string is an object. When a function returns an object it normally creates a local instance of the class, sets its data members, and then returns it. Here is an example of how the InventoryItem object used in Program 7-9 could be created in the storeValues function and then returned to the calling function. Notice that this new version of the storeValues function does not accept any arguments, and its return type is now InventoryItem rather than void.

```
InventoryItem storeValues()
{
   InventoryItem tempItem;   // Local InventoryItem object
   int partNum;              // Local variables to hold user input
   string description;
   int qty;
   double price;

   // Code to get the data from the user goes here.

   // Store the data in the InventoryItem object and return it.
   tempItem.storeInfo(partNum, description, qty, price);
   return tempItem;
}
```

The main function could then create part like this:

```
InventoryItem part = storeValues();
```

Program 7-10 revises Program 7-9 to incorporate the techniques we have just discussed. The function previously named storeValues is renamed createItem, as it now creates an InventoryItem object and returns it to main. The showValues function now receives part as a constant reference instead of having it passed by value, as before.

# Program 7-10

```
1 // This program uses a constant reference parameter.
2 // It also shows how to return an object from a function.
3 #include <iostream>
4 #include <iomanip>
5 #include <string>
6 using namespace std;
7
```