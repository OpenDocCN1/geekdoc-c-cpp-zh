In pseudocode, the algorithm for this function is:

+   1. If the dispenser is not empty,
+      a. Show and prompt the customer to enter the cost of the item.
+      b. Get the amount entered by the customer.
+      c. If the amount entered by the customer is less than the cost of the product,
+         i. Show and prompt the customer to enter the additional amount.
+         ii. Calculate the total amount entered by the customer.
+      d. If the amount entered by the customer is at least the cost of the product,
+         i. Update the amount in the cash register by adding the amount entered by the user.
+         ii. Sell the product—that is, decrement the number of items in the dispenser by 1.
+         iii. Display an appropriate message.
+      e. If the amount entered by the user is less than the cost of the item, return the amount.
+   2. If the dispenser is empty, tell the user that this product is sold out.

This definition of the function sellProduct is:

```
```cpp
void sellProduct(dispenserType& product,
                 cashRegister& pCounter)
{
   int amount; //variable to hold the amount entered
   int amount2; //variable to hold the extra amount needed
   if (product.getNoOfItems() > 0) //if the dispenser is not
      //empty
   {
      cout << "Please deposit " << product.getCost()
           << " cents." << endl;
      cin >> amount;

      if (amount < product.getCost())
      {
         cout << "Please deposit another "
              << product.getCost() - amount
              << " cents." << endl;
         cin >> amount2;
         amount = amount + amount2;
      }
   }
```
```