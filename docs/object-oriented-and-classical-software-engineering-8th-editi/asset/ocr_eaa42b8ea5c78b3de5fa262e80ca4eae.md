important issues. As a consequence of Miller's Law (Section 2.5), we can concentrate on only approximately seven chunks (units of information) at a time. Accordingly, we use stepwise refinement to defer nonessential decisions until later while focusing on the key issues.

As will be seen in the course of this book, stepwise refinement underlies many analysis techniques, design and implementation techniques, and even testing and integration techniques. Stepwise refinement is of critical importance within the context of the object-oriented paradigm, because the underlying life-cycle model is iterative and incremental.

The following mini case study illustrates how stepwise refinement can be used in the design of a product.

# Mini Case Study

# 5.1.1 Stepwise Refinement Mini Case Study

The mini case study presented in this section may seem almost trivial in that it involves updating a sequential master file, a common operation in many application areas. This choice of a simple, familiar problem is to enable you to concentrate on stepwise refinement rather than on the application domain.

Design a product to update the sequential master file containing name and address data for the monthly magazine True Life Software Disasters. There are three types of transactions: insertions, modifications, and deletions, with transaction codes 1, 2, and 3, respectively. The transaction types are

+   Type 1: INSERT (a new subscriber into the master file)
+   Type 2: MODIFY (an existing subscriber record)
+   Type 3: DELETE (an existing subscriber record)

Transactions are sorted in alphabetical order by name of subscriber. If more than one transaction is performed for a given subscriber, the transactions for that subscriber are sorted so that insertions occur before modifications and modifications before deletions.

The first step in designing a solution is to set up a typical file of input transactions, such as that shown in Figure 5.1. The file contains five records: DELETE BROWN, INSERT HARRIS, MODIFY JONES, DELETE JONES, and INSERT SMITH. (It is not unusual to perform both a modification and a deletion of the same subscriber in one run.)

FIGURE 5.1 Input transaction records for the sequential master file update.

| Transaction Type | Name | Address |
| :--- | :--- | :--- |
| 3 | Brown | |
| 1 | Harris | 2 Oak Lane, Townsville |
| 2 | Jones | Box 345, Tarrytown |
| 3 | Jones | |
| 1 | Smith | 1304 Elm Avenue, Oak City |