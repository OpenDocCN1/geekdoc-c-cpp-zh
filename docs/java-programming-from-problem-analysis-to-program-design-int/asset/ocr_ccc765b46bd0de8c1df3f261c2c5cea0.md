![](bbox=[0.28, 0.12, 0.81, 0.3])

# FIGURE 10-14 UML class diagram of the class HighInterestSavings

CertificateOfDeposit: A certificate of deposit account is a bank account. Therefore, it inherits all the properties of a bank account. In addition, it has instance variables to store the number of CD maturity months, the interest rate, and the current CD month. The named constants, instance variables, and methods of this class are listed in Figure 10-15, which also shows the UML class diagram of the class CertificateOfDeposit.

![](bbox=[0.28, 0.49, 0.81, 0.81])

# FIGURE 10-15 UML class diagram of the class CertificateOfDeposit

To create various types of accounts, we can use a Vector object. Recall from Chapter 9 that a Vector object can increase in size if additional accounts are needed to be created. The elements of the Vector are of type BankAccount, and six different kinds of bank