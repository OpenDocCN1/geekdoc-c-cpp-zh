# DISPLAY 10.7 Alternative BankAccount Class Implementation (part 1 of 4)

Notice that the public members of BankAccount look and behave exactly the same as in Display 10.6

```
//Demonstrates an alternative implementation of the class BankAccount.
#include <iostream>
#include <cmath>
using namespace std;
//Class for a bank account:
class BankAccount
{
public:
    BankAccount(int dollars, int cents, double rate);
    //Initializes the account balance to $dollars.cents and
    //initializes the interest rate to rate percent.
    BankAccount(int dollars, double rate);
    //Initializes the account balance to $dollars.00 and
    //initializes the interest rate to rate percent.
    BankAccount( );
    //Initializes the account balance to $0.00 and the
    //interest rate to 0.0%.
    void set(int dollars, int cents, double rate);
    //Postcondition: The account balance has been set to $dollars.cents;
    //The interest rate has been set to rate percent.
    void set(int dollars, double rate);
    //Postcondition: The account balance has been set to $dollars.00.
    //The interest rate has been set to rate percent.
    void update( );
    //Postcondition: One year of simple interest has been
    //added to the account balance.
    double get_balance( );
    //Returns the current account balance.
    double get_rate( );
    //Returns the current account interest rate as a percentage.
    void output(ostream& outs);
    //Precondition: If outs is a file output stream, then
    //outs has already been connected to a file.
    //Postcondition: Account balance and interest rate
    //have been written to the stream outs.
private:
    int dollars_part;
    int cents_part;
    double interest_rate;
    //Expressed as a fraction, for example, 0.057 for 5.7%
```