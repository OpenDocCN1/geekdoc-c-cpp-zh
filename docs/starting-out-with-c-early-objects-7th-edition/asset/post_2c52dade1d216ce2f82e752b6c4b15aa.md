
```
// This client program uses the Account class to perform simple banking
// operations. This file should be combined into a project along with
// the Account.h, Account.cpp, Charges.h, and Charges.cpp files.
// ******************************************************************
#include <iostream>
#include <iomanip>
#include <string>
#include "Account.h"
#include "Charges.h"
#include <cctype>
using namespace std;

// Function prototypes
void makeDeposit(Account &);
void makeWithdrawal(Account &);

int main()
{
   Account savings; // Account object to model savings account
   char choice; // To hold a 'D', 'W', or 'Q' // For input validation
   char choice2; // To hold a 'Y' or 'N' // For input validation

   cout << fixed << showpoint << setprecision(2);

   do
   {
      displayMenu(); // This returns only on uppercase A = Q
      choice = inputChar(); // This returns only on uppercase A = Q
      switch(choice)
      {
         case 'A': cout << "The current balance is $" <<
            savings.getBalance() << endl;
            break;
         case 'B': cout << "There have been " <<
            savings.getTransactions() <<
            " transactions.\n";
         case 'C': cout << "Interest earned for this period: $"
            savings.getInterest() << endl;
            break;
         case 'D':
            cout << "Enter deposit amount: ";
            cin >> savings;
            break;
         case 'W': makeWithdrawal(savings);
            break;
         case 'E': savings.getInterest();
            cout << "Interest added: ";
         }
      } while(choice != 'Q');
      return 0;
}

/*******************************************************************
 *
 *  This function displays the menu on the screen.
 *******************************************************************/

void displayMenu()
{
    cout << "\nMENU\n";
    cout << "----------------\n";
    cout << "a) Display the account balance\n";
    cout << "b) Display the number of transactions\n";
    cout << "c) Display interest earned for this period\n";
    cout << "d) Make a deposit\n";
    cout << "e) Make a withdrawal\n";
    cout << "g) Exit the program\n";
    cout << "Enter your choice: ";
}

/*******************************************************************
 *
 *  This function accepts a reference to an Account object,
 *  prompts the user for the dollar amount of the deposit,
 *  and the makesDeposit member of the Account object in
 *  then called. *
void makeDeposit(Account &account)
{
    double dollars;
    cout << "Enter the amount of the deposit: ";
    cin >> dollars;
    account.makeDeposit(dollars);
}

/* This function accepts a reference to an Account object. *
 * It displays a menu and gets the user's selection. *
 * The selection is returned as an int. */
void makeWithdrawal(Account &account)
{
    double dollars;
    cout << "Enter the amount of the withdrawal: ";
    cin >> dollars;
    if (account.withdraw(dollars))
        cout << "ERROR: withdrawal amount too large.\n";
}
```

## Program Output with Example Input Shown in Bold

- Note
- 1) Display the balance.
- 2) Display the number of transactions
- 3) Display the interest earned for this period
- 4) Make a deposit

a) Make a withdrawal
b) Display the account balance
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Exit the program

Enter your choice: d[Enter]
Enter the amount of the deposit: 900[Enter]
Deposit successful

Press any key to return to main menu...

a) Make a withdrawal
b) Display the account balance
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Exit the program

Enter your choice: a[Enter]

Name: John Smith
Account number: 100
Balance: 900.00

Press any key to return to main menu...

a) Make a withdrawal
b) Display the account balance
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Exit the program

Enter your choice: d[Enter]
Enter the amount of the withdrawal: 700[Enter]
Withdrawal successful

Press any key to return to main menu...

a) Make a withdrawal
b) Display the account balance
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Exit the program

Enter your choice: a[Enter]

Name: John Smith
Account number: 100
Balance: 200.00

Press any key to return to main menu...

a) Make a withdrawal
b) Display the account balance
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Exit the program

Enter your choice: d[Enter]
Enter the amount of the withdrawal: 300[Enter]

a) Display the account balance
b) Display the number of transactions
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Show all transactions
h) Exit this period
Enter your choice: h[Enter]
Interest added.
The current balance is $113.50
Enter your choice: h[Enter]
a) Display the account balance
b) Display the number of transactions
c) Display the interest earned for this period
d) Make a deposit
e) Make a withdrawal
f) Add interest for this period
g) Show all transactions
h) Exit this period
Enter your choice: h[Enter]

## 7.15 Introduction to Object-Oriented Analysis and Design

The planning phase of any program's development is extremely important. It is during this phase that the programmer carefully examines the program requirements and determines what the program must be able to do. In OOP terms, this phase of program development is known as the object-oriented analysis phase. It is during this time that the programmer determines what classes will be used.

The process of object-oriented analysis includes the following steps:

- 1. Identify the classes and objects to be used in the program.
- 2. Define the attributes for each class.
- 3. Define the behaviors for each class.
- 4. Define the relationships between classes.

Let's look at each step more closely.

### 1. Identify the Classes and Objects.

Remember, a class is a package that consists of data and procedures that perform operations on the data. In order to define the classes that appear in a program, the programmer should think about what objects and classes are needed to perform procedures or actions are required for each class.

For example, consider a restaurant that uses an object-oriented program to enter customer orders. A customer order is a list of menu items, with quantities and special instructions. In this list to charge the customer, so a class could be created to model it. Also, the restaurant's menu has several main entrees, appetizers, side dishes, and beverages to choose from. A class could be designed to represent menu items as well.

Classes can be easily designed to model real-world objects, such as customer orders and a restaurant's menu items. Here are some other types of items that may be candidates for classes in a program:

- User-interface components, such as
  - windows, menus, and dialog boxes
- Input/output devices, such as the keyboard,
  - mouse, display, and printer
- Physical objects, such as vehicles,
  - machines, or manufactured products
- Recordkeeping items, such as customer
  - histories, and payroll records
- A role played by a human (employee, client,
  - teacher, student, and so forth).

### 2. Define Each Class's Attributes.

A class's attributes are the data elements used to describe an object instantiated from the class.

They are all the values needed for the object to function properly in the program. Using the restaurant example, here is the beginning of a possible specification for a menuItem class.

```
Class name: menuItem
Attributes: itemName
            price
            category // 1 = appetizer, 2 = salad, 3 = entree
                     // 4 = side dish, 5 = dessert, 6 = beverage
```

And here is the beginning of a possible specification for a CustomerOrder class.

```
Class name: CustomerOrder
Attributes: orderNumber
            tableNumber
            serverNumber
            date
            time
            items // a list of MenuItem objects
            totalPrice
            tip
```

### 3. Define Each Class's Behaviors.

Once the class's attributes have been defined, the programmer must identify the activities, or behaviors, each class must be capable of performing. For example, some of the activities a MenuItem class should be able to perform include: changing a price displaying a price

Some of the activities the CustomerOrder class should be able to perform include: accepting the information for a new order adding an item to an existing order returning any information on a previously stored order calculating the total price of all items on an order printing a list of ordered items for the
