# 4.17 What will the following program display?

```
#include <iostream>
using namespace std;

int main()
{
    int funny = 7, serious = 15;
    funny = serious % 2;
    if (funny == 1)
    {
        funny = 0;
        serious = 0;
    }
    else if (funny == 2)
    {
        funny = 10;
        serious = 10;
    }
    else
    {
        funny = 1;
        serious = 1;
    }
    cout << funny << " " << serious << endl;
    return 0;
}
```

# 4.18 The following program is used in a bookstore to determine how many discount coupons a customer gets. Complete the table that appears after the program.

```
#include <iostream>
using namespace std;

int main()
{
    int numBooks, numCoupons;
    cout << "How many books are being purchased? ";
    cin >> numBooks;
    if (numBooks < 1)
        numCoupons = 0;
    else if (numBooks < 3)
        numCoupons = 1;
    else if (numBooks < 5)
        numCoupons = 2;
    else
        numCoupons = 3;
    cout << "The number of coupons to give is " << numCoupons
         << endl;
    return 0;
}
```