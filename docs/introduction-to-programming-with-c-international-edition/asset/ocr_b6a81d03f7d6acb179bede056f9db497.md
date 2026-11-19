```
constructor                   11 Loan::Loan(double rate, int years, double amount)
                                    12 {
                                    13     annualInterestRate = rate;
                                    14     numberOfYears = years;
                                    15     loanAmount = amount;
                                    16 }
                                    17 
accessor function               18 double Loan::getAnnualInterestRate()
                                    19 {
                                    20     return annualInterestRate;
                                    21 }
                                    22 
accessor function               23 int Loan::getNumberOfYears()
                                    24 {
                                    25     return numberOfYears;
                                    26 }
                                    27 
accessor function               28 double Loan::getLoanAmount()
                                    29 {
                                    30     return loanAmount;
                                    31 }
                                    32 
mutator function                33 void Loan::setAnnualInterestRate(double rate)
                                    34 {
                                    35     annualInterestRate = rate;
                                    36 }
                                    37 
mutator function                38 void Loan::setNumberOfYears(int years)
                                    39 {
                                    40     numberOfYears = years;
                                    41 }
                                    42 
mutator function                43 void Loan::setLoanAmount(double amount)
                                    44 {
                                    45     loanAmount = amount;
                                    46 }
                                    47 
get monthly payment             48 double Loan::getMonthlyPayment()
                                    49 {
                                    50     double monthlyInterestRate = annualInterestRate / 1200;
                                    51     return loanAmount * monthlyInterestRate / (1 -
                                    52         (pow(1 / (1 + monthlyInterestRate), numberOfYears * 12)));
                                    53 }
                                    54 
get total payment               55 double Loan::getTotalPayment()
                                    56 {
                                    57     return getMonthlyPayment() * numberOfYears * 12;
                                    58 }
                                    59 
```

From a class developer's perspective, a class is designed for use by many different customers. In order to be useful in a wide range of applications, a class should provide a variety of ways for customization through constructors, properties, and functions.

The Loan class contains two constructors, three get functions, three set functions, and the functions for finding monthly payment and total payment. You can construct a Loan object by using the no-arg constructor or the one with three parameters: annual interest rate, number of years, and loan amount. The three get functions, getAnnualInterestRate, getNumberOfYears, and getLoanAmount, return annual interest rate, payment years, and loan amount, respectively.