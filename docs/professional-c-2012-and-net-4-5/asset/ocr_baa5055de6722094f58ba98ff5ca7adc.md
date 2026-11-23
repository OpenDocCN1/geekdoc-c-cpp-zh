Local ID: bdfc1edc-a67e-4ccc-9a5c-cbdfe0fe1977:1
Distributed ID: 00000000-0000-0000-0000-000000000000
Abort the Transaction (y/n)? y
Transaction aborted
TX completed
Creation Time: 7:30:49 PM
Status: Aborted
Local ID: bdfc1edc-a67e-4ccc-9a5c-cbdfe0fe1977:1
Distributed ID: 00000000-0000-0000-0000-000000000000

With the second output of the application that follows, the transaction is not aborted by the user. The transaction has the status committed, and the data is written to the database:

TX Created
Creation Time: 7:33:04 PM
Status: Active
Local ID: 70b8da71-fa24-4e69-98bd-18b931206efa:1
Distributed ID: 00000000-0000-0000-0000-000000000000
Abort the Transaction (y/n)? n
TX completed
Creation Time: 7:33:04 PM
Status: Committed
Local ID: 70b8da71-fa24-4e69-98bd-18b931206efa:1
Distributed ID: 00000000-0000-0000-0000-000000000000

# Transaction Promotion

System.Transactions supports promotable transactions. Depending on the resources that participate with the transaction, either a local or a distributed transaction is created. SQL Server has supported promotable transactions since SQL Server 2005. So far, you have seen only local transactions. With all the previous examples, the distributed transaction ID was always set to 0, and only the local ID was assigned. With a transaction that does not support promotion, a distributed transaction is created. If multiple resources are added to the transaction, the transaction may start as a local transaction and be promoted to a distributed transaction as required. Such a promotion happens when multiple SQL Server database connections are added to the transaction. The transaction starts as a local transaction and then is promoted to a distributed transaction.

The console application is now changed to add a second student by using the same transaction object tx. Because every AddStudent method opens a new connection, two connections are associated with the transaction after the second student is added (code file TransactionSamples/Program.cs):

```
static void TransactionPromotion()
{
    var tx = new CommittableTransaction();
    Utilities.DisplayTransactionInformation("TX created",
        tx.TransactionInformation);
    try
    {
        var s1 = new Student
        {
            FirstName = "Matthias",
            LastName = "Nagel",
            Company = "C# Innovation"
        };
```