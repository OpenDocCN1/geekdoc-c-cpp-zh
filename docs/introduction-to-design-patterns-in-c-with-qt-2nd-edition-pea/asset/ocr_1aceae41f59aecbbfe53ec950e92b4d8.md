```
protected:
    unsigned m_AcctNo;
    double m_Balance;
    QString m_Owner;
};
```

```
class InsecureAccount: public Account {
public:
    InsecureAccount(unsigned acctno, double bal, QString owner);
    QString toString() const; 2
    void deposit(double amt, QDate postDate); 3
};
{ . . . }
```

+   1. Overrides base function.
+   2. Overrides base method and hides toString(char).
+   3. Does not override a method, but hides all Account::deposit() methods.

# Function Hiding

A member function of a derived class with the same name as a function in the base class hides all functions in a base class with that name. In such a case

+   - Only the derived class function can be called directly.
+   - The class scope resolution operator :: must be used to call hidden base functions explicitly.

Example 6.19 shows the difference between a hidden and an inaccessible member.

# EXAMPLE 6.19 src/derivation/overload/account-client.cpp

```
#include "account.h"
#include <QTextStream>

int main() {
    InsecureAccount acct(12345, 321.98, "Luke Skywalker");
    acct.deposit(6.23); 1
    acct.m_Balance += 6.23; 2
    acct.Account::deposit(6.23); 3
    // ... more client code
    return 0;
}
```