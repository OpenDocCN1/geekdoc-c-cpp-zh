One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both string objects match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the first mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the first mismatched character in the first operand is greater than its counterpart in the second operand.

For example, assume a program has the following definitions:

```
string name1 = "Mary";
string name2 = "Mark";
```

The value in name1, "Mary", is greater than the value in name2, "Mark". This is because the first three characters in name1 have the same ASCII values as the first three characters in name2, but the 'y' in the fourth position of "Mary" has a greater ASCII value than the 'k' in the corresponding position of "Mark".

Any of the relational operators can be used to compare two string objects. Here are some of the valid comparisons of name1 and name2.

```
name1 > name2 // true
name1 <= name2 // false
name1 == name2 // true
```

string objects can also, of course, be compared to string literals:

```
name1 < "Mary Jane" // true
```

Program 21 further demonstrates how relational operators can be used with string objects.

# Program 21

```
// This program uses relational operators to compare a string
// entered by the user with valid stereo part numbers.

#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const double PRICE_A = 249.0,
                  PRICE_B = 299.0;

   string partNum; // Holds a stereo part number

   // Display available parts and get the user's selection
   cout << "The stereo part numbers are:\n"
        << "Boom Box: part number S-29A \n"
        << "Shelf Model: part number S-29B \n"
        << "Enter the part number of the stereo you\n"
```