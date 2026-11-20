File-matching programs must deal with certain problems that do not arise in single-file programs. For example, a match does not always occur. If a customer on the master file has not made any purchases or cash payments in the current business period, no record for this customer will appear on the transaction file. Similarly, a customer who did make some purchases or cash payments could have just moved to this community, and if so, the company may not have had a chance to create a master record for this customer.

Write a complete file-matching accounts receivable program. Use the account number on each file as the record key for matching purposes. Assume that each file is a sequential text file with records stored in increasing account-number order.

+   a) Define class TransactionRecord. Objects of this class contain an account number and amount for the transaction. Provide methods to modify and retrieve these values.

+   b) Modify class AccountRecord in Fig. 17.4 to include method combine, which takes a TransactionRecord object and combines the balance of the AccountRecord object and amount value of the TransactionRecord object.

+   c) Write an application to test the program. Use the sample account data in Figs. 17.22 and 17.23. Run the program to create the files trans.txt and oldmast.txt to be used by your file-matching program.

| Master file account number | Name | Balance |
|---|---|---|
| 100 | Alan Jones | 348.17 |
| 300 | Mary Smith | 27.19 |
| 500 | Sam Sharp | 0.00 |
| 700 | Suzy Green | -14.22 |

Fig. 17.22 | Sample data for master file.

| Transaction file account number | Transaction amount |
|---|---|
| 100 | 27.14 |
| 300 | 62.11 |
| 400 | 100.56 |
| 900 | 82.17 |

Fig. 17.23 | Sample data for transaction file.

+   d) Create class FileMatch to perform the file-matching functionality. The class should contain methods that read oldmast.txt and trans.txt. When a match occurs (i.e., records with the same account number appear in both the master file and the transaction file), add the dollar amount in the transaction record to the current balance in the master record, and write the “newmast.txt” record. (Assume that purchases are indicated by positive amounts in the transaction file and payments by negative amounts.) When there’s a master record for a particular account, but no corresponding transaction record, merely write the master record to “newmast.txt”. When there’s a transaction record, but no corresponding master record, print to a log file the message “Unmatched transaction record for account number...” (fill in the account number from the transaction record). The log file should be a text file named “log.txt”.