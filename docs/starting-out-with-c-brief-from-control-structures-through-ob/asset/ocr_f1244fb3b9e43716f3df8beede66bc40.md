```
// Constructor
StockPurchase(const Stock &stockObject, int numShares)
{
    stock = stockObject;
    shares = numShares;
}
// Accessor function
double getCost() const
{
    return shares * stock.getSharePrice();
}
#endif
```

The second constructor for the StockPurchase class accepts a Stock object representing the stock that is being purchased, and an int representing the number of shares to purchase. In line 18 we see the first collaboration: the StockPurchase constructor makes a copy of the Stock object by using the Stock class's copy constructor. The next collaboration takes place in the getCost function. This function calculates and returns the cost of the stock purchase. In line 23 it calls the Stock class's getSharePrice function to determine the stock's price per share. Program 14-16 demonstrates this class.

# Program 14-16

```
// Stock trader program
#include <iostream>
#include <iomanip>
#include "Stock.h"
#include "StockPurchase.h"
using namespace std;

int main()
{
   int sharesToBuy; // Number of shares to buy

   // Create a Stock object for the company stock. The
   // trading symbol is XYZ and the stock is currently
   // priced at $9.62 per share.
   Stock xyzCompany("XYZ", 9.62);

   // Display the symbol and current share price.
   cout << setprecision(2) << fixed << showpoint;
   cout << "XYZ Company's trading symbol is "
        << xyzCompany.getSymbol() << endl;
   cout << "The stock is currently $"
        << xyzCompany.getSharePrice()
        << " per share.\n";

   // Get the number of shares to purchase.
   cout << "How many shares do you want to buy? ";
   cin >> sharesToBuy;
```