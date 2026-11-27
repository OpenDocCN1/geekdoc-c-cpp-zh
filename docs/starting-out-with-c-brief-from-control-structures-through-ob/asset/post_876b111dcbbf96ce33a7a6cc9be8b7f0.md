
## Accessing Members of Objects in an Array

Objects in an array are accessed with subscripts, just like any other data type in an array. For example, to call the setUnits member function of inventory[2], the following statement could be used:

```
inventory[2].setUnits(30);
```

This statement sets the units variable of inventory[2] to the value 30. Program 13-13 shows an array of InventoryItem objects being used in a complete program. (This file is stored in the Student Source Code Folder Chapter 13\\InventoryItem Version 3.)

### Program 13-13

```
// This program demonstrates an array of class objects.
#include <iostream>
#include <iomanip>
#include "InventoryItem.h"
using namespace std;

int main()
{
   const int NUM_ITEMS = 5;
   InventoryItem inventory[NUM_ITEMS] = {
      InventoryItem("Hammer", 6.95, 12),
      InventoryItem("Wrench", 8.75, 20),
      InventoryItem("Pliers", 3.75, 10),
      InventoryItem("Ratchet", 7.95, 14),
      InventoryItem("Screwdriver", 2.50, 22) };

   cout << setw(14) << "Inventory Item" 
        << setw(8) << "Cost" << setw(8)
        << setw(16) << "Units on Hand\n";
   cout << "-------------------------------------------\n";
   for (int i = 0; i < NUM_ITEMS; i++)
   {
      cout << setw(14) << inventory[i].getDescription();
      cout << setw(8) << inventory[i].getCost();
      cout << setw(7) << inventory[i].getUnits() << endl;
   }
   return 0;
}
```

### Program Output

| Inventory Item | Cost | Units on Hand |
| :--- | :--- | :--- |
| Hammer | 6.95 | 12 |
| Wrench | 8.75 | 20 |
| Pliers | 3.75 | 10 |
| Ratchet | 7.95 | 14 |
| Screwdriver | 2.5 | 22 |

## Checkpoint

13.21 What will the following program display on the screen?

```
#include <iostream>
using namespace std;

class Tank
{
private:
    int gallons;
public:
    Tank()
    { gallons = 50; }
    Tank(int gal)
    { gallons = gal; }
    int getGallons()
    { return gallons; }
};

int main()
{
    Tank storage[3] = { 10, 20 };
    for (int index = 0; index < 3; index++)
        cout << storage[index].getGallons() << endl;
    return 0;
}
```

13.22 What will the following program display on the screen?

```
#include <iostream>
using namespace std;

class Package
{
private:
    int value;
public:
    Package()
    { value = 7; cout << value << endl; }
    Package(int v)
    { value = v; cout << value << endl; }
    ~Package()
    { cout << value << endl; }
};

int main()
{
    Package obj1(4);
    Package obj2();
    Package obj3(2);
    return 0;
}
```

13.23 In your answer for Checkpoint 13.22 indicate for each line of output whether the line is displayed by a constructor #1, constructor #2, or the destructor.

13.24 Why would a member function be declared private?

13.25 Define an array of three InventoryItem objects.

13.26 Complete the following program so it defines an array of Yard objects. The program should use a loop to ask the user for the length and width of each Yard.

```cpp
#include <iostream>
using namespace std;

class Yard
{
private:
    int length, width;
public:
    Yard()
    {
    }
    void setLength(int len)
    {
        length = len;
    }
    void setWidth(int w)
    {
        width = w;
    }
};

int main()
{
    // Finish this program
}
```

## 13.13 Focus on Problem Solving and Program Design: An OOP Case Study

You are a programmer for the Home Software Company. You have been assigned to develop a class that models the basic workings of a bank account. The class should perform the following tasks:

- Save the account balance.
- Save the number of transactions performed on the account.
- Allow deposits to be made to the account.
- Allow withdrawals to be taken from the account.
- Calculate interest for the period.
- Report the current account balance at any time.
- Report the current number of transactions at any time.

### Private Member Variables

Table 13-4 lists the private member variables needed by the class.

| Variable | Description |
| :--- | :--- |
| balance | A double that holds the current account balance. |
| interestRate | A double that holds the interest rate for the period. |
| interest | A double that holds the interest earned for the current period. |
| transactions | An integer that holds the current number of transactions. |

### Public Member Functions

Table 13-5 lists the public member functions needed by the class.

| Function | Description |
|---|---|
| Constructor | Takes arguments to be initially stored in the balance and interestRate members. The default value for the balance is zero and the default value for the interest rate is 0.045. |
| setInterestRate | Takes a double argument which is stored in the interestRate member. |
| makeDeposit | Takes a double argument, which is the amount of the deposit. This argument is added to balance. |
| withdraw | Takes a double argument which is the amount of the withdrawal. This value is subtracted from the balance, unless the withdrawal amount is greater than the balance. If this happens, the function reports an error. |
| calcInterest | Takes no arguments. This function calculates the amount of interest for the current period, stores this value in the interest member, and then adds it to the balance member. |
| getInterestRate | Returns the current interest rate (stored in the interestRate member). |
| getBalance | Returns the current balance (stored in the balance member). |
| getInterest | Returns the interest earned for the current period (stored in the interest member). |
| getTransactions | Returns the number of transactions for the current period (stored in the transactions member). |

### The Class Declaration

The following listing shows the class declaration.

```
Contents of Account.h

1 // Specification file for the Account class.
2 #ifndef ACCOUNT_H
3 #define ACCOUNT_H
4
5 class Account
6 {
7 private:
8 double balance; // Account balance
9 double interestRate; // Interest rate for the period
10 double interest; // Interest earned for the period
11 int transactions; // Number of transactions
12 public:
13 Account(double iRate = 0.045, double bal = 0)
14 { balance = bal;
15 interestRate = iRate;
16 interest = 0;
17 transactions = 0; }
18
19 void setInterestRate(double iRate)
20 { interestRate = iRate; }
21
22 void makeDeposit(double amount)
23 { balance += amount; transactions++; }
24
25 void withdraw(double amount); // Defined in Account.cpp
26
27 void calcInterest()
28 { interest = balance * interestRate; balance += interest; }
29
30 double getInterestRate() const
31 { return interestRate; }
32
33 double getBalance() const
34 { return balance; }
35
36 double getInterest() const
37 { return interest; }
38
39 int getTransactions() const
40 { return transactions; }
41 };
42 #endif
```

### The withdraw Member Function

The only member function not written inline in the class declaration is withdraw. The purpose of that function is to subtract the amount of a withdrawal from the balance member. If the amount to be withdrawn is greater than the current balance, however, no withdrawal is made. The function returns true if the withdrawal is made, or false if there is not enough in the account.

### Contents of Account.cpp

```
1 // Implementation file for the Account class.
2 #include "Account.h"
3
4 bool Account::withdraw(double amount)
5 {
6 if (balance < amount)
7 return false; // Not enough in the account
8 else
9 {
10 balance -= amount;
11 transactions++;
12 return true;
13 }
14 }
```

### The Class's Interface

The balance, interestRate, interest, and transactions member variables are private, so they are hidden from the world outside the class. The reason is that a programmer with direct access to these variables might unknowingly commit any of the following errors.

- A deposit or withdrawal might be made without the transactions member being incremented.
- A withdrawal might be made for more than is in the account. This will cause the balance member to have a negative value.
- The interest rate might be calculated and the balance member adjusted, but the amount of interest might not get recorded in the interest member.
- The wrong interest rate might not be used.

Because of the potential for these errors, the class contains public member functions that ensure the proper steps are taken when the account is manipulated.

### Implementing the Class

Program 13-14 shows an implementation of the Account class. It presents a menu for displaying a savings account's balance, number of transactions, and interest earned. It also allows the user to deposit an amount into the account, make a withdrawal from the account, and calculate the interest earned for the current period.

### Program 13-14

```
// This program demonstrates the Account class.
#include <iostream>
#include <cctype>
#include <iomanip>
#include "Account.h"
using namespace std;

// Function prototypes
void displayMenu();
void makeDeposit(Account &);
void withdrawal(Account &);

int main()
{
   Account savings; // Savings account object
   char choice; // Menu selection

   // Set numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   do
   {
      // Display the menu and get a valid selection.
      displayMenu();
      cin >> choice;
```
