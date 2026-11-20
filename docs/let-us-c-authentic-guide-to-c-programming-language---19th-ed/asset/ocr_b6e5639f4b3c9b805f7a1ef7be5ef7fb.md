+   (d) Write a program to encrypt/decrypt a file using:

+   (1) Offset cipher: In this cipher each character from the source file is offset with a fixed value and then written to the target file.

For example, if character read from the source file is 'A', then write a character represented by 'A' + 128 to the target file.

+   (2) Substitution cipher: In this cipher for each character read from the source file a corresponding predetermined character is written to the target file.

For example, if character 'A' is read from the source file, then a 'I' would be written to the target file. Similarly, every 'B' would be substituted by '5' and so on.

+   (e) In the file 'CUSTOMER.DAT' there are 10 records with the following structure:

```
struct customer
{
    int acno; char name[ 30 ]; float balance ;
};
```

In another file 'TRANSACTIONS.DAT' there are several records with the following structure:

```
struct trans
{
    int acno; char trans_type; float amount ;
};
```

The element trans_type contains D/W indicating deposit or withdrawal of amount. Write a program to update 'CUSTOMER.DAT' file, i.e., if the trans_type is 'D' then update the balance of 'CUSTOMER.DAT' by adding amount to balance for the corresponding acno. Similarly, if trans_type is 'W' then subtract the amount from balance. However, while subtracting the amount ensure that the amount should not get overdrawn, i.e., at least 100 Rs. should remain in the account.

+   (f) There are 10 records present in a file with the following structure:

```
struct date { int d, m, y ; };
struct employee
{
    int empcode[ 6 ] ; char empname[ 20 ] ;
};
```