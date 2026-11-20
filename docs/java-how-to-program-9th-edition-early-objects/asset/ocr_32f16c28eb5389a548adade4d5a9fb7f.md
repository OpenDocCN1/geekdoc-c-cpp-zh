```
// get references to bank database and screen
BankDatabase bankDatabase = getBankDatabase();
Screen screen = getScreen();

// get the available balance for the account involved
double availableBalance =
bankDatabase.getAvailableBalance( getAccountNumber() );

// get the total balance for the account involved
double totalBalance =
bankDatabase.getTotalBalance( getAccountNumber() );

// display the balance information on the screen
screen.displayMessageLine( "\nBalance Information:" );
screen.displayMessage( " - Available balance: " );
screen.displayDollarAmount( availableBalance );
screen.displayMessage( "\n - Total balance: " );
screen.displayDollarAmount( totalBalance );
screen.displayMessageLine( "" );
} // end method execute
} // end class BalanceInquiry
```

Fig. 13.21 | Class BalanceInquiry represents a balance-inquiry ATM transaction. (Part 2 of 2).

Class BalanceInquiry overrides Transaction's abstract method execute to provide a concrete implementation (lines 14–36) that performs the steps involved in a balance inquiry. Lines 18–19 get references to the bank database and the ATM's screen by invoking methods inherited from superclass Transaction. Lines 22–23 retrieve the available balance of the account involved by invoking method getAvailableBalance of bankDatabase. Line 23 uses inherited method getAccountNumber to get the account number of the current user, which it then passes to getAvailableBalance. Lines 26–27 retrieve the total balance of the current user's account. Lines 30–35 display the balance information on the ATM's screen. Recall that displayDollarAmount takes a double argument and outputs it to the screen formatted as a dollar amount. For example, if a user's availableBalance is 1000.5, line 32 outputs $1,000.50. Line 35 inserts a blank line of output to separate the balance information from subsequent output (i.e., the main menu repeated by class ATM after executing the BalanceInquiry).

# 13.4.10 Class Withdrawal

Class Withdrawal (Fig. 13.22) extends Transaction and represents a withdrawal ATM transaction. This class expands upon the “skeleton” code for this class developed in Fig. 13.12. Recall from the class diagram of Fig. 13.10 that class Withdrawal has one attribute, amount, which line 6 models as an int field. Figure 13.9 models associations between class Withdrawal and classes Keypad and CashDispenser, for which lines 7–8 implement reference-type attributes keypad and cashDispenser, respectively. Line 11 declares a constant corresponding to the cancel menu option. We'll soon discuss how the class uses this constant.