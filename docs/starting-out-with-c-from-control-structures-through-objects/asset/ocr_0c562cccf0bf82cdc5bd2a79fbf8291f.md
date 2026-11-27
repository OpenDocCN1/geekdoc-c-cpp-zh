To determine the sale price you perform two calculations:

+   - First, you get the amount of the discount, which is 20 percent of the item's regular price.
+   - Second, you subtract the discount amount from the item's regular price. This gives you the sale price.

Program 2-23 shows how this is done in C++.

# Program 2-23

```
// This program calculates the sale price of an item
// that is regularly priced at $59.95, with a 20 percent
// discount subtracted.
#include <iostream>
using namespace std;

int main()
{
   // Variables to hold the regular price, the
   // amount of a discount, and the sale price.
   double regularPrice = 59.95, discount, salePrice;

   // Calculate the amount of a 20% discount.
   discount = regularPrice * 0.2;

   // Calculate the sale price by subtracting the
   // discount from the regular price.
   salePrice = regularPrice - discount;

   // Display the results.
   cout << "Regular price: $" << regularPrice << endl;
   cout << "Discount amount: $" << discount << endl;
   cout << "Sale price: $" << salePrice << endl;
   return 0;
}
```

# Program Output

```
Regular price: $59.95
Discount amount: $11.99
Sale price: $47.96
```

Line 11 defines three variables. The regularPrice variable holds the item's regular price, and is initialized with the value 59.95. The discount variable will hold the amount of the discount once it is calculated. The salePrice variable will hold the item's sale price.

Line 14 calculates the amount of the 20 percent discount by multiplying regularPrice by 0.2. The result is stored in the discount variable. Line 18 calculates the sale price by subtracting discount from regularPrice. The result is stored in the salePrice variable. The cout statements in lines 21 through 23 display the item's regular price, the amount of the discount, and the sale price.