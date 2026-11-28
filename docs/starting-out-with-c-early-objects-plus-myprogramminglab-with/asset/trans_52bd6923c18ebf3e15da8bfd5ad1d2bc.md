

```
24
25    void calcInterest()
26    {    interest = balance * intRate;
27        balance += interest;
28    }
29
30    double getBalance()
31    {    return balance;
32    }
33
34    double getInterest()
35    {    return interest;
36    }
37
38    int getTransactions()
39    {    return transactions;
40    }
41    };
```

## withdraw 成员函数

类声明中唯一未内联定义的成员函数是取款函数 withdraw。该函数的目的是从 balance 成员中减去取款金额。但是，如果要取出的金额大于当前余额，则不会进行取款。如果取款成功，该函数返回 true；如果账户余额不足，则返回 false。

## Account.cpp 的内容

```
// Account.cpp is the Account class function implementation file.
#include "Account.h"

bool Account::withdraw(double amount)
{
    if (balance < amount)
        return false; // Not enough in the account
    else
    {
        balance -= amount;
        transactions++;
        return true;
    }
}
```

## 类接口

balance、intRate、interest 和 transactions 成员变量是私有的，因此对类外部隐藏。这是因为直接访问这些变量的程序员可能会不知不觉地犯下以下任何错误：

- 可能会进行存款或取款，而未对 transactions 成员进行递增。
- 可能会取出超过账户余额的金额。这会导致 balance 成员出现负值。
- 可能会计算利率并调整 balance 成员，但利息金额可能不会记录在 intRate 成员中。
- 可能会使用错误的利率。

由于存在这些潜在错误，该类包含公共成员函数，以确保在操作账户时采取正确的步骤。

## 实现类

程序 7-17 展示了 Account 类的实现。它提供了一个菜单，用于显示储蓄账户的余额、交易次数和已赚取的利息。它还允许用户向账户存入金额、从账户取出金额，并计算当前期间赚取的利息。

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
void withdrawal(Account &);

int main()
{
   const char MAX_CHOICE = '7';
   Account savings;      // Account object to model savings account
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
         case '3': cout << "Interest earned for this period: $";
                  cout << savings.getInterest() << endl;
                  break;

         case '4': makeDeposit(savings);
                  break;

         case '5': withdrawal(savings);
                  break;

         case '6': savings.calcInterest();
                  cout << "Interest added.\n";
         }
         while(choice != '7');
         return 0;

/********************************************************************
         displayMenu
*     This function displays the user's menu on the screen.     *
********************************************************************/
void displayMenu()
{
    cout << "\n\n            MENU\n\n";
    cout << "1) Display the account balance\n";
    cout << "2) Display the number of transactions\n";
    cout << "3) Display interest earned for this period\n";
    cout << "4) Make a deposit\n";
    cout << "5) Make a withdrawal\n";
    cout << "6) Add interest for this period\n";
    cout << "7) Exit the program\n";
    cout << "Enter your choice: ";
}
/********************************************************************
         getChoice
*     This function gets, validates, and returns the user's choice. *
********************************************************************/
char getChoice(char max)
{
    char choice = cin.get();
    cin.ignore();    // Bypass the '\n' in the input buffer

    while (choice < '1' || choice > max)
    {
        cout << "Choice must be between 1 and " << max << ". "
            << "Please re-enter choice: ";
        choice = cin.get();   // Bypass the '\n' in the input buffer
        cin.ignore();
    }
    return choice;
}

/********************************************************************
 *                      makeDeposit                                *
 * This function accepts a reference to an Account object.         *
 * The user is prompted for the dollar amount of the deposit,      *
 * and the makeDeposit member of the Account object is             *
 * then called.                                                    *
 ********************************************************************/
void makeDeposit(Account &account)
{
   double dollars;

   cout << "Enter the amount of the deposit: ";
   cin >> dollars;
   cin.ignore();
   account.makeDeposit(dollars);
}

/********************************************************************
 *                      withdraw                                   *
 * This function accepts a reference to an Account object.         *
 * The user is prompted for the dollar amount of the withdrawal,   *
 * and the withdraw member of the Account object is then called.   *
 ********************************************************************/
void withdraw(Account &account)
{
   double dollars;

   cout << "Enter the amount of the withdrawal: ";
   cin >> dollars;
   cin.ignore();

   if (account.withdraw(dollars))
      cout << "ERROR: Withdrawal amount too large.\n\n";
}
```

## 程序输出（示例输入以粗体显示）

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Display the interest for this period
7) Exit the program
Enter your choice: **4**[Enter]
Enter the amount of the deposit: **500**[Enter]

Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Display the interest for this period
7) Exit the program
Enter your choice: **1**[Enter]
The current balance is $500.00
(program output continues)
```

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Add interest for this period
7) Exit the program
Enter your choice: 5[Enter]
Enter the amount of the withdrawal: 700[Enter]
ERROR: Withdrawal amount too large.
```

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Add interest for this period
7) Exit the program
Enter your choice: 5[Enter]
Enter the amount of the withdrawal: 200[Enter]
```

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Add interest for this period
7) Exit the program
Enter your choice: 6[Enter]
Interest added.
```

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Add interest for this period
7) Exit the program
Enter your choice: 1[Enter]
The current balance is: $313.50
```

```
Menu
1) Display the account balance
2) Display the number of transactions
3) Display interest earned for this period
4) Make a deposit
5) Make a withdrawal
6) Add interest for this period
7) Exit the program
Enter your choice: 7[Enter]
```

