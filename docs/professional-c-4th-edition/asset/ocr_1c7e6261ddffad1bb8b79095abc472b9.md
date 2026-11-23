```
std::string getString() const,
private:
std::string doubleToString(double inValue) const;
double stringToDouble(std::string_view inString) const;
double mValue;
};
```

NOTE This code uses the C++17 std::string_view class. If your compiler is not yet C++17 compliant, you can replace std::string_view with const std::string&.

This version of the class stores the data only as a double. If the client sets the data as a string, it is converted to a double. If the text is not a valid number, the double value is set to 0.0. The class definition shows two new methods to set and retrieve the text representation of the cell, and two new private helper methods to convert a double to a string and vice versa. Here are the implementations of all the methods:

```
#include "SpreadsheetCell.h"
using namespace std;

void SpreadsheetCell::setValue(double inValue)
{
    mValue = inValue;
}

double SpreadsheetCell::getValue() const
{
    return mValue;
}

void SpreadsheetCell::setString(string_view inString)
{
    mValue = stringToDouble(inString);
}

string SpreadsheetCell::getString() const
{
    return doubleToString(mValue);
}

string SpreadsheetCell::doubleToString(double inValue) const
{
    return to_string(inValue);
}

double SpreadsheetCell::stringToDouble(string_view inString) const
{
    return strtod(inString.data(), nullptr);
}
```