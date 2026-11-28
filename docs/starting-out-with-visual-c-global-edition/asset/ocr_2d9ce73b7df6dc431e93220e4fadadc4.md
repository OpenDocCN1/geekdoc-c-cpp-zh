```
public string AccountNumber
{
    get { return _accountNumber; }
    set { _accountNumber = value; }
}
// InterestRate property
public decimal InterestRate
{
    get { return _interestRate; }
    set { _interestRate = value; }
}
// Balance property
public decimal Balance
{
    get { return _balance; }
    set { _balance = value; }
}
```

# Program 10-4 Completed code for the CDAccount.cs file in the CD Account Test application

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CD_Account_Test
{
    class CDAccount : SavingsAccount
    {
        // Field
        private string _maturityDate;

        // Constructor
        public CDAccount()
        {
            _maturityDate = "";
        }

        // MaturityDate property
        public string MaturityDate
        {
            get { return _maturityDate; }
            set { _maturityDate = value; }
        }
    }
```

# Program 10-5 Completed code for Form1 in the CD Account Test application

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
```