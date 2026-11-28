# Program 9-3 (continued)

```
public:
Inventory() // Default constructor
{ itemCode = "XXX"; description = " "; price = 0.0; }

Inventory(string c, string d, double p) // 3 argument constructor
{ itemCode = c;
description = d;
price = p;
}

// Add methods setCode, setDescription, and setPrice here.

// Get functions to retrieve member variable values
string getCode() const
{ string code = itemCode;
return code;
}

string getDescription() const
{ string d = description;
return d;
}

double getPrice() const
{ return price;
}

}; // End Inventory class declaration

// Program that uses the Inventory class

// Function prototype
int search(const Inventory[], int, string);

/*******************************************************************
* main
********************************************************************/
int main()
{
const int SIZE = 6;

// Create and initialize the array of Inventory objects
Inventory silverware[SIZE] =
{ Inventory("S15", "soup spoon", 2.35),
Inventory("S12", "teaspoon", 2.19),
Inventory("F15", "dinner fork", 3.19),
Inventory("F09", "salad fork", 2.25),
Inventory("K33", "knife", 2.35),
Inventory("K41", "steak knife", 4.15) };

string desiredCode; // The itemCode to search for
int pos; // Position of desired object in the array
char doAgain; // Look up another price (Y/N)?
```