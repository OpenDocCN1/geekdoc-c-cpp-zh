# Program Output

The following items are in inventory:
Description: Hammer
Cost: $6.95
Units on Hand: 12

Description: Pliers
Cost: $0.00
Units on Hand: 0

Description: Wrench
Cost: $8.75
Units on Hand: 20

# Only One Default Constructor and One Destructor

When an object is defined without an argument list for its constructor, the compiler automatically calls the default constructor. For this reason, a class may have only one default constructor. If there were more than one constructor that could be called without an argument, the compiler would not know which one to call by default.

Remember, a constructor whose parameters all have a default argument is considered a default constructor. It would be an error to create a constructor that accepts no parameters along with another constructor that has default arguments for all its parameters. In such a case the compiler would not be able to resolve which constructor to execute.

Classes may also only have one destructor. Because destructors take no arguments, the compiler has no way to distinguish different destructors.

# Other Overloaded Member Functions

Member functions other than constructors can also be overloaded. This can be useful because sometimes you need several different ways to perform the same operation. For example, in the InventoryItem class we could have overloaded the setCost function as shown here:

```
void setCost(double c)
{
 cost = c;
}

void setCost(string c)
{
 cost = atof(c.c_str());
}
```

The first version of the function accepts a double argument and assigns it to cost. The second version of the function accepts a string object. This could be used where you have the cost of the item stored in a string object. The function calls the atof function to convert the string to a double, and assigns its value to cost.