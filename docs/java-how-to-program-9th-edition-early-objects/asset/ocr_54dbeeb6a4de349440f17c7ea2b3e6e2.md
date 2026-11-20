```
15 // method overriding execute
16 @Override
17 public void execute()
18 {
19 // end method execute
20 } // end class Withdrawal
```

Fig. 13.12 | Java code for class Withdrawal based on Figs. 13.9 and 13.10. (Part 2 of 2.)

> **Software Engineering Observation 13.2**
> Several UML modeling tools can convert UML-based designs into Java code, speeding the implementation process considerably. For more information on these tools, visit our UML Resource Center at www.deitel.com/UML/.

Congratulations on completing the case study's design portion! We implement the ATM system in Java code in Section 13.4. We recommend that you carefully read the code and its description. The code is abundantly commented and precisely follows the design with which you're now familiar. The accompanying description is carefully written to guide your understanding of the implementation based on the UML design. Mastering this code is a wonderful culminating accomplishment after studying Sections 12.2–12.7 and 13.2–13.3.

# Self-Review Exercises for Section 13.3

+   13.4 The UML uses an arrow with a ______ to indicate a generalization relationship.
+   a) solid filled arrowhead
+   b) triangular hollow arrowhead
+   c) diamond-shaped hollow arrowhead
+   d) stick arrowhead

+   13.5 State whether the following statement is true or false, and if false, explain why: The UML requires that we underline abstract class names and method names.

+   13.6 Write Java code to begin implementing the design for class Transaction specified in Figs. 13.9 and 13.10. Be sure to include private reference-type attributes based on class Transaction's associations. Also be sure to include public get methods that provide access to any of these private attributes that the subclasses require to perform their tasks.

# 13.4 ATM Case Study Implementation

This section contains the complete working 673-line implementation of the ATM system. We consider the classes in the order in which we identified them in Section 12.3—ATM, Screen, Keypad, CashDispenser, DepositSlot, Account, BankDatabase, Transaction, BalanceInquiry, Withdrawal and Deposit.

We apply the guidelines discussed in Sections 13.2–13.3 to code these classes based on how we modeled them in the UML class diagrams of Figs. 13.9 and 13.10. To develop the bodies of class methods, we refer to the activity diagrams in Section 12.5 and the communication and sequence diagrams presented in Section 12.7. Our ATM design does not specify all the program logic and may not specify all the attributes and operations required to complete the ATM implementation. This is a normal part of the object-oriented design