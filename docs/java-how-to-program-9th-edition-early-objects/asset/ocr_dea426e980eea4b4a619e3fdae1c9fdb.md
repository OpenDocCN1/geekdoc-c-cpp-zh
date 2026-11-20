```
// determine which type of Transaction to create
switch ( type )
{
   case BALANCE_INQUIRY: // create new BalanceInquiry transaction
      temp = new BalanceInquiry(
         currentAccountNumber, screen, bankDatabase );
      break;
   case WITHDRAWAL: // create new Withdrawal transaction
      temp = new Withdrawal( currentAccountNumber, screen,
         bankDatabase, keypad, cashDispenser );
      break;
   case DEPOSIT: // create new Deposit transaction
      temp = new Deposit( currentAccountNumber, screen,
         bankDatabase, keypad, depositSlot );
      break;
} // end switch
} // end method createTransaction
} // end class ATM
```

Fig. 13.13 | Class ATM represents the ATM. (Part 4 of 4)

Lines 15–18 declare integer constants that correspond to the four options in the ATM’s main menu (i.e., balance inquiry, withdrawal, deposit and exit). Lines 21–30 declare the constructor, which initializes the class’s attributes. When an ATM object is first created, no user is authenticated, so line 23 initializes userAuthenticated to false. Likewise, line 24 initializes currentAccountNumber to 0 because there’s no current user yet. Lines 25–28 instantiate new objects to represent the ATM’s parts. Recall that class ATM has composition relationships with classes Screen, Keypad, CashDispenser and DepositSlot, so class ATM is responsible for their creation. Line 29 creates a new BankDatabase. [Note: If this were a real ATM system, the ATM class would receive a reference to an existing database object created by the bank. However, in this implementation we’re only simulating the bank’s database, so class ATM creates the BankDatabase object with which it interacts.]

# ATM Method run

The class diagram of Fig. 13.10 does not list any operations for class ATM. We now implement one operation (i.e., public method) in class ATM that allows an external client of the class (i.e., class ATMCaseStudy) to tell the ATM to run. ATM method run (lines 33–50) uses an infinite loop (lines 36–49) to repeatedly welcome a user, attempt to authenticate the user and, if authentication succeeds, allow the user to perform transactions. After an authenticated user performs the desired transactions and chooses to exit, the ATM resets itself, displays a goodbye message to the user and restarts the process. We use an infinite loop here to simulate the fact that an ATM appears to run continuously until the bank turns it off (an action beyond the user’s control). An ATM user has the option to exit the system but not the ability to turn off the ATM completely.

# Authenticating a User

In method run’s infinite loop, lines 39–43 cause the ATM to repeatedly welcome and attempt to authenticate the user as long as the user has not been authenticated (i.e., !user-