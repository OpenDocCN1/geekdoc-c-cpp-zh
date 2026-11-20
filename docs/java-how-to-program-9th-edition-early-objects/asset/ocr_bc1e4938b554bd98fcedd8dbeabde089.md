(in UML notation). Figure 12.18 thus specifies that operation authenticateUser takes two parameters—userAccountNumber and userPIN, both of type Integer. When we implement the system in Java, we’ll represent these parameters with int values.

Class BankDatabase operations getAvailableBalance, getTotalBalance, credit and debit also each require a userAccountNumber parameter to identify the account to which the database must apply the operations, so we include these parameters in the class diagram of Fig. 12.18. In addition, operations credit and debit each require a Double parameter amount to specify the amount of money to be credited or debited, respectively.

# Identifying and Modeling Operation Parameters for Class Account

Figure 12.19 models class Account’s operation parameters. Operation validatePIN requires only a userPIN parameter, which contains the user-specified PIN to be compared with the account’s PIN. Like their BankDatabase counterparts, operations credit and debit in class Account each require a Double parameter amount that indicates the amount of money involved in the operation. Operations getAvailableBalance and getTotalBalance in class Account require no additional data to perform their tasks. Class Account’s operations do not require an account-number parameter to distinguish between Accounts, because these operations can be invoked only on a specific Account object.

![](bbox=[0.36, 0.46, 0.64, 0.64])

Fig. 12.19 | Class Account with operation parameters.

# Identifying and Modeling Operation Parameters for Class Screen

Figure 12.20 models class Screen with a parameter specified for operation displayMessage. This operation requires only a String parameter message that indicates the text to be displayed. Recall that the parameter types listed in our class diagrams are in UML notation, so the String type listed in Fig. 12.20 refers to the UML type. When we implement the system in Java, we’ll use the Java class String to represent this parameter.

![](bbox=[0.39, 0.84, 0.61, 0.91])

Fig. 12.20 | Class Screen with operation parameters.