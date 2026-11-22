Line 14 calculates the amount of the 20 percent discount by multiplying regularPrice by 0.2. The result is stored in the discount variable. Line 18 calculates the sale price by subtracting discount from regularPrice. The result is stored in the salePrice variable. The cout statements in lines 21 through 23 display the item's regular price, the amount of the discount, and the sale price.

# In the Spotlight:

# Using the Modulus Operator and Integer Division

The modulus operator (%) is surprisingly useful. For example, suppose you need to extract the rightmost digit of a number. If you divide a number by 10, the remainder will be the rightmost digit. For instance, 123 + 10 = 12 with a remainder of 3. In a computer program you would use the modulus operator to perform this operation. Recall that the modulus operator divides an integer by another integer, and gives the remainder. This is demonstrated in Program 24. The program extracts the rightmost digit of the number 12345.

# Program 24

```
// This program extracts the rightmost digit of a number.
#include <iostream>
using namespace std;

int main()
{
   int number = 12345;
   int rightmost = number % 10;

   cout << "The rightmost digit in "
        << number << " is "
        << rightmost << endl;

   return 0;
}
```

# Program Output

The rightmost digit in 12345 is 5

Interestingly, the expression number % 100 will give you the rightmost two digits in number, the expression number % 1000 will give you the rightmost three digits in number, etc.

The modulus operator (%) is useful in many other situations. For example, Program 25 converts 125 seconds to an equivalent number of minutes, and seconds.