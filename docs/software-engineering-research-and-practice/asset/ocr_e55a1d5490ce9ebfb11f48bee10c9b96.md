A group can be divided into subgroups according to one of the criteria defined above. Of course, an operation or a classifier can belong to different groups or subgroups. For example, from the classifiers listed in Table 1, the group of classifiers based on the pattern Bean contains these items: AccountBean, BankManagerBean, BankTransactionBean, CheckingAccountBean, CustomerBean, DepositBean, SavingAccountBean and WithdrawalBean.

added to ensure unique identifiers classes in the UML profile. We also see examples of existing constraints between these concepts. For instance, one can see in the figure that we find, among others, that all classifiers that implement the concept of classifier Entity also implement the get operation concept.

# 2.2 Overview

To illustrate our approach, we use a “toy” banking system containing 47 classifiers as described in Table 1. We can see easily in this table by the classifiers’ names some PICs like Account and Customer and some PSCs like Bean and Home. Figure 2 describes a part of the UML profile model of the system’s implementation platform and Figure 3 describes its PIM which is the result of our approach.

The UML profile (see figure 2) shows the different concepts present in the implementation platform. Note the different prefix, capturing the kinds of concepts have been

# Table 1. Classifier names

| Account | AccountBean | AccountCMP |
| AccountData | AccountHome | AccountUtil |
| BankManager | AccountUtilHome | BankManagerHome |
| BankManagerSession | BankManagerBean | BankManagerUtil |
| BankTransaction | BankManagerHome | BankTransaction |
| BankTransactionHome | BankManagerUtil | BankTransactionBean |
| BankTransactionUtil | BankTransactionBean | BankTransactionData |
| CheckingAccount | BankTransactionHome | CheckingAccount |
| CheckingAccountHome | BankTransactionUtil | CheckingAccountData |
| CheckingAccountUtil | CheckingAccountBean | CheckingAccountCMP |
| Customer | CheckingAccountHome | Customer |
| CustomerBean | CheckingAccountUtil | CustomerData |
| CustomerHome | CustomerBean | CustomerHome |
| CustomerUtil | CustomerHome | CustomerUtil |
| Deposit | CustomerUtil | Deposit |
| DepositHome | DepositBean | DepositData |
| DepositUtil | DepositHome | DepositUtil |
| SavingAccount | DepositUtil | SavingAccount |
| SavingAccountBean | SavingAccountCMP | SavingAccountData |
| SavingAccountHome | SavingAccountBean | SavingAccountHome |
| WithdrawalBean | SavingAccountHome | SavingAccountUtil |
| | WithdrawalBean | Withdrawal |
| | WithdrawalCMP | WithdrawalData |

![](bbox=[0.07, 0.4, 0.93, 0.62])

A part of the UML profile model of the system's implementation platform

![](bbox=[0.07, 0.65, 0.93, 0.87])

The PIM of the system