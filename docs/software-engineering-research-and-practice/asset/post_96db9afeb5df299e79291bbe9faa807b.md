

A group can be divided into subgroups according to one of the criteria defined above. Of course, an operation or a classifier can belong to different groups or subgroups. For example, from the classifiers listed in Table 1, the group of classifiers based on the pattern Bean contains these items: AccountBean, BankManagerBean, BankTransactionBean, CheckingAccountBean, CustomerBean, DepositBean, SavingAccountBean and WithdrawalBean.

added to ensure unique identifiers classes in the UML profile. We also see examples of existing constraints between these concepts. For instance, one can see in the figure that we find, among others, that all classifiers that implement the concept of classifier Entity also implement the get operation concept.

## 2.2 Overview

To illustrate our approach, we use a “toy” banking system containing 47 classifiers as described in Table 1. We can see easily in this table by the classifiers’ names some PICs like Account and Customer and some PSCs like Bean and Home. Figure 2 describes a part of the UML profile model of the system’s implementation platform and Figure 3 describes its PIM which is the result of our approach.

The UML profile (see figure 2) shows the different concepts present in the implementation platform. Note the different prefix, capturing the kinds of concepts have been

## Table 1. Classifier names

| Account | AccountBean | AccountCMP |
|---|---|---|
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

![](img/c6b1bfa9df48bd78e0ae00d345623c12_16_0.png)

A part of the UML profile model of the system's implementation platform

![](img/c6b1bfa9df48bd78e0ae00d345623c12_16_1.png)

The PIM of the system

The PIM (see Figure 3) presents the domain classes of the system and the relationships between them. A banking transaction is performed on an account and is run by a manager (BankManager). Two types of accounts are available: CheckingAccount and SavingAccount. Two types of banking transactions are identified: deposit and Withdrawal.

Our approach is based on the hypothesis that the code related to an implementation platform has a particular characteristic that distinguishes it from others: it is repetitive or semi-repetitive. This assumption was the basis of our previous work that proposes the discovery of the UML profile model of the system's implementation platform [5]. So, it becomes possible to identify the business vocabulary by filtering out the implementation platform related code. The business vocabulary extracted will enable the discovery of the PIM of a legacy system.

Our PIM discovery approach is divided mainly into 5 steps.

### 2.2.1 Discovering class PICs

The first step discovers class PICs by looking in the system's PSM for words representing them. This step uses the rule R1. This rule assumes that a class PIC implements at least two concepts of implementation platform.

Rule 1 (R1). A classifier C in the PSM is related to a class PIC P whose name is that of C in which any occurrence of the name of a classifier PSC has been removed. This link is provided if P is bound to more than one classifier PSM.

In our toy system, we discover the following Class PICs related to the classifiers: Account, BankManager, BankTransaction, CheckingAccount, Customer, Deposit, SavingAccount and Withdrawal. For example, we discover that the Account class PIC is bound to at least two classifiers (AccountBean and AccountHome) after removing in their names occurrences of the name of Bean and Home classifier PICs.

### 2.2.2 Discovering attribute PICs

The second step of the PIM discovery aims to discover, for each PIC class, attribute PICs bound to it by searching for words in the vocabulary of the PSM that could represent them. This step is based on the rule R2. The rationale of this rule is that an attribute of an implementation platform will be repetitively present in a group of PSM classifiers implementing an issue of the platform.

Rule 2 (R2). An attribute of a classifier PSM bound to a PIC class is related to a homonymous attribute PIC if an attribute of the same name does not belong to each classifier of one of the subgroups of a classifier PSC in connection with a criterion of the implementation of an interface or classifier inheritance.

In our toy system, the attribute accountNumber of the PSM classifier AccountData bound to the class PIC Account is in turn related to the attribute PIC accountNumber, because no subgroup of a classifier PSC sees its classifiers share a homonymous attribute. This rule discovers that the attribute cachedRemoteHome of the PSM classifier AccountUtil also bound the class PIC Account is not an attribute PIC because all classifiers of a subgroup of the classifier PSC Util contain an attribute of the same name.

### 2.2.3 Discovering operation PICs

The third step of the PIM discovery aims to identify, for each PIC class, operation PICs bound to it by searching for words in the vocabulary of the PSM that could represent them. This step is based on the rule R3. The rationale of this rule is the same as the previous one.

Rule 3 (R3). An operation of a classifier PSM bound to a PIC class is related to a homonymous operation PIC if an operation of the same name does not belong to each classifier of one of the subgroups of a classifier PSC in connection with a criterion of the implementation of an interface or classifier inheritance and the name of this operation is not bound to a PSM operation. Each occurrence of a name of a PSC in the name and type of each parameter of this operation is removed.

In our toy system, since all classifiers of the group bound to the classifier PSC Bean have the operation ejbActivate, this operation is not an operation PIC bound to the class Account. But, the operation saveTransaction of the classifier PSM BankManager represents an operation PIC related to the class PIC BankManager because no subgroup of a classifier PSC sees its classifiers share a homonymous operation.

### 2.2.4 Discovering parameter PICs

The fourth step of the PIM discovery aims to identify, for each of operation PIC, parameter bound to it by searching for words in the vocabulary of the PSM that could represent them. This step is represented by the rule R4.

Rule 4 (R4). A parameter P1 of an operation O1 of a classifier PSM c1, where O1 is connected to a homonymous operation O2 of a PIC class c2, represents a parameter PIC if P1 is bound to an element of the PIM, by first of the following conditions apply:

- if there is an attribute A1 of c1 where A1 is bound to an attribute A2 (respectively an association end AE) of c2 and A1 is linked to P1 by data flow analysis, then P1 is linked to A2 (AE respectively);
- if there is an attribute A1 of c1 where A1 is bound to an attribute A2 (respectively an association end AE) of c2 where the name is the longest pattern in the name of P1, then P1 is linked to A2 (AE respectively);
- if the name of c2 is the longest pattern in the name of P1, then P1 is linked to c2.

