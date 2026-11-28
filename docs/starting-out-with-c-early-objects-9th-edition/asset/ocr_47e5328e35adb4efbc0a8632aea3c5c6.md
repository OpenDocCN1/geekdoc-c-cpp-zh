# Program 7-16

```
// This program uses two strongly typed enumerated data types.
#include <iostream>
using namespace std;
enum class Presidents { MCKINLEY, ROOSEVELT, TAFT };
enum class VicePresidents { ROOSEVELT, FAIRBANKS, SHERMAN };
int main()
{
   Presidents prez = Presidents::ROOSEVELT;
   VicePresidents vp1 = VicePresidents::ROOSEVELT;
   VicePresidents vp2 = VicePresidents::SHERMAN;
   cout << static_cast<int>(prez) << " " << static_cast<int>(vp1)
        << " " << static_cast<int>(vp2) << endl;
   return 0;
}
```

# Program Output

1 0 2

# 7.14 Home Software Company OOP Case Study

You are a programmer for the Home Software Company assigned to develop a class that models the basic workings of a bank account. The class should perform the following tasks:

+   - Save the account balance.
+   - Save the number of transactions performed on the account.
+   - Allow deposits to be made to the account.
+   - Allow withdrawals to be taken from the account.
+   - Calculate interest for the period.
+   - Report the current account balance at any time.
+   - Report the current number of transactions at any time.

# Private Member Variables

Table 7-2 lists the private member variables needed by the class.

| Variable | Description |
| :--- | :--- |
| balance | A double that holds the current account balance |
| intRate | A double that holds the interest rate for the period |
| interest | A double that holds the interest earned for the current period |
| transactions | An integer that holds the current number of transactions |