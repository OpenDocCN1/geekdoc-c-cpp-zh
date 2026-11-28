+   - A withdrawal might be made for more than is in the account. This will cause the balance member to have a negative value.
+   - The interest rate might be calculated and the balance member adjusted, but the amount of interest might not get recorded in the intRate member.
+   - The wrong interest rate might be used.

Because of the potential for these errors, the class contains public member functions that ensure the proper steps are taken when the account is manipulated.

# Implementing the Class

Program 7-17 shows an implementation of the Account class. It presents a menu for displaying a savings account's balance, number of transactions, and interest earned. It also allows the user to deposit an amount into the account, make a withdrawal from the account, and calculate the interest earned for the current period. All the files needed for this program are located in the Chapter 7 programs folder on the book's companion website.

```
// This client program uses the Account class to perform simple
// banking operations. This file should be combined into a
// project along with the Account.h and Account.cpp files.
#include <iostream>
#include <iomanip>
#include "Account.h"
using namespace std;

// Function prototypes
void displayMenu();
char getChoice(char);
void makeDeposit(Account &);
void withdraw(Account &);

int main()
{
   const char MAX_CHOICE = '7';
   Account savings; // Account object to model savings account
   char choice;

   cout << fixed << showpoint << setprecision(2);
   do
   {
      displayMenu();
      choice = getChoice(MAX_CHOICE); // This returns only '1' - '7'
      switch(choice)
      {
         case '1': cout << "The current balance is $";
                   cout << savings.getBalance() << endl;
                   break;
         case '2': cout << "There have been ";
                   cout << savings.getTransactions()
                        << " transactions.\n";
                   break;
   }
}
```