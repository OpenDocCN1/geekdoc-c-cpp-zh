
- b) False. These four streams are created automatically for you. The <iostream> header must be included in a file to use them. This header includes declarations for each predefined stream object.
- c) True. The files will be closed when destructors for ifstream, ofstream or fstream objects execute when the stream objects go out of scope or before program execution terminates, but it’s a good programming practice to close all files explicitly with close once they’re no longer needed.
- d) Member function seekg can be used to reposition the “put” or “get” file-position pointer to the beginning of the file.
- e) True.
- f) False. In most cases, sequential file records are not of uniform length. Therefore, it’s possible that updating a record will cause other data to be overwritten.
- g) True.
- h) False. Records in a random-access file normally are of uniform length.
- i) False. It’s possible to seek from the beginning of the file, from the end of the file and from the current position in the file.

## 14.3

```
a) ifstream inOldMaster( "oldmast.dat", ios::in );
b) ifstream inTransaction( "trans.dat", ios::in );
c) ofstream outNewMaster( "newmast.dat", ios::out );
d) inOldMaster >> accountNumber >> name >> currentBalance;
e) inTransaction >> accountNumber >> dollarAmount;
f) outNewMaster << accountNum << " " << name << " " << currentBalance;
```

## 14.4

- a) Error: The file payables.dat has not been opened before the attempt is made to output data to the stream.
- Correction: Use ostream function open to open payables.dat for output.
- b) Error: The incorrect ifstream object is being used to read a record from the file named payables.dat.
- Correction: Use ifstream object inPayable to refer to payables.dat.
- c) Error: The file’s contents are discarded because the file is opened for output (ios::out).
- Correction: To add data to the file, open the file either for updating (ios::ate) or for appending (ios::app).

## Exercises

## 14.5 (Fill in the Blanks) Fill in the blanks in each of the following:

- a) Computers store large amounts of data on secondary storage devices as _______.
- b) The standard stream objects declared by header <iostream> are _______, _______, _______ and _______.
- c) ostream member function _______ outputs a character to the specified stream.
- d) ostream member function _______ is generally used to write data to a randomly accessed file.
- e) istream member function _______ repositions the file-position pointer in a file.

## 14.6 (File Matching)

Exercise 14.3 asked you to write a series of single statements. Actually, these statements form the core of an important type of file-processing program, namely, a file-matching program. In commercial data processing, it’s common to have several files in each application system. In an accounts receivable system, for example, there is generally a master file containing detailed information about each customer, such as the customer’s name, address, telephone number, outstanding balance, credit limit, discount terms, contract arrangements and, possibly, a condensed history of recent purchases and cash payments.

As transactions occur (e.g., sales are made and cash payments arrive), they're entered into a file. At the end of each business period (a month for some companies, a week for others and a day in some cases), the file of transactions (called trans.dat in Exercise 14.3) is applied to the master file (called oldmast.dat in Exercise 14.3), thus updating each account's record of purchases and payments. During an updating run, the master file is rewritten as a new file (newmast.dat), which is then used at the end of the next business period to begin the updating process again.

File-matching programs must deal with certain problems that do not exist in single-file programs. For example, a match does not always occur. A customer on the master file might not have made any purchases or cash payments in the current business period, and therefore no record for this customer will appear on the transaction file. Similarly, a customer who did make some purchases or cash payments may have just moved to this community, and the company may not have had a chance to create a master record for this customer.

Use the statements from Exercise 14.3 as a basis for writing a complete file-matching accounts receivable program. Use the account number on each file as the record key for matching purposes. Assume that each file is a sequential file with records stored in increasing order by account number.

We want a master file (i.e., a record with the same account number appears on both the master and transaction files), add the dollar amount on the transaction file to the current balance on the master file, and write the newmast.dat record. (Assume purchases are indicated by positive amounts on the transaction file and payments are indicated by negative amounts.) When there is a master record for a particular account but no corresponding transaction record, merely write the master record to newmast.dat. When there is a transaction record but no corresponding master record, print the error message “Unmatched transaction record for account number ...” (fill in the account number from the transaction record).

## 14.7 (File Matching Test Data)

After writing the program of Exercise 14.6, write a simple program to create some test data for checking out the program. Use the following sample account data:

| Account number | Name | Balance |
|---|---|---|
| 100 | Alan Jones | 348.17 |
| 300 | Mary Smith | 27.19 |
| 500 | Sam Sharp | 0.00 |
| 700 | Suzy Green | -14.22 |

| Account number | Transaction amount |
|---|---|
| 100 | 27.14 |
| 300 | 62.11 |
| 400 | 100.56 |
| 900 | 82.17 |

## 14.8 (File Matching Test)

Run the program of Exercise 14.6, using the files of test data created in Exercise 14.7. Print the new master file. Check that the accounts have been updated correctly.

## 14.9 (File Matching Enhancement)

It's common to have several transaction records with the same record key, because a particular customer might make several purchases and cash payments during a business period. Rewrite your accounts receivable file-matching program of Exercise 14.6 to provide for the possibility of handling several transaction records with the same record key. Modify the test data of Exercise 14.7 to include the following additional transaction records:

| Account number | Dollar amount |
|---|---|
| 300 | 83.89 |
| 700 | 80.78 |
| 700 | 1.53 |

## 14.10

Write a series of statements that accomplish each of the following. Assume that we've defined class Person that contains the private data members

```cpp
char lastName[ 15 ];
char firstName[ 10 ];
int age;
int id;
```

and public member functions

```cpp
// accessor functions for id
void setId( int );
int getId() const;

// accessor functions for lastName
void setLastName( const char * );
string getLastName() const;

// accessor functions for firstName
void setFirstName( const char * );
string getFirstName() const;

// accessor functions for age
void setAge( int );
int getAge() const;
```

Also assume that any random-access files have been opened properly.

- a) Initialize nameage.dat with 100 records that store values lastName = "unassigned", firstName = "" and age = 0.
- b) Input 10 last names, first names and ages, and write them to the file.
- c) Update a record that already contains information. If the record does not contain information, inform the user "No info".
- d) Delete a record that contains information by reinitializing that particular record.

## 14.11 (Hardware Inventory)

You are the owner of a hardware store and need to keep an inventory that can tell you what different tools you have, how many of each you have on hand and the cost of each one. Write a program that initializes the random-access file hardware.dat to 100 empty records, lets you input the data concerning each tool, enables you to list all your tools, lets you delete a record for a tool that you no longer have and lets you update any information in the file. The tool identification number should be the record number. Use the following information to start your file:
