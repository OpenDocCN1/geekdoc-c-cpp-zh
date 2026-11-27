```
// Destructor
~InventoryItem()
{
delete [] description;
}

// Mutator functions
void setDescription(char *d)
{
strcpy(description, d);
}

void setCost(double c)
{
cost = c;
}

void setUnits(int u)
{
units = u;
}

// Accessor functions
const char *getDescription() const
{
return description;
}

double getCost() const
{
return cost;
}

int getUnits() const
{
return units;
}
};
#endif
```

This version of the class has a private member function named createDescription. The purpose of the function is to allocate a specified amount of memory for the description pointer and copy a string to the allocated memory. The function is called from all three of the constructors. You can see why this function should be private. If it were ever called by code outside the class, the value already stored for the item description would be lost.

# 13.12 Arrays of Objects

**CONCEPT:** You may define and work with arrays of class objects.

As with any other data type in C++, you can define arrays of class objects. An array of InventoryItem objects could be created to represent a business's inventory records. Here is an example of such a definition:

```
InventoryItem inventory[40];
```

This statement defines an array of 40 InventoryItem objects. The name of the array is inventory, and the default constructor is called for each object in the array.

If you wish to define an array of objects and call a constructor that requires arguments, you must specify the arguments for each object individually in an initializer list. Here is an example:

```
InventoryItem inventory[3] = {"Hammer", "Wrench", "Pliers"};
```