Status: Committed
Local ID: 50126e07-cd28-4e0f-421f-a85a8e14a4a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Creation Time: 8:13:25 PM
Status: Committed
Local ID: 50126e07-cd28-4e0f-421f-a85a8e14a4a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

# Ambient Transactions

The biggest advantage of the classes in the System.Transactions namespace is the ambient transactions feature. With ambient transactions, there is no need to manually enlist a connection with a transaction; this is done automatically from the resources supporting ambient transactions.

An ambient transaction is associated with the current thread. You can get and set the ambient transaction with the static property Transaction.Current. APIs supporting ambient transactions check this property to get an ambient transaction and enlist with the transaction. ADO.NET connections support ambient transactions.

You can create a CommittableTransaction object and assign it to the property Transaction.Current to initialize the ambient transaction. Another way to create ambient transactions is with the TransactionScope class. The constructor of the TransactionScope creates an ambient transaction.

Important methods of the TransactionScope class are Complete and Dispose. The Complete method sets the happy bit for the scope, and the Dispose method finishes the scope and commits or rolls back the transaction if the scope is a root scope.

Because the TransactionScope class implements the IDisposable interface, you can define the scope with the using statement. The default constructor creates a new transaction. Immediately after creating the TransactionScope instance, the transaction is accessed with the get accessor of the property Transaction.Current to display the transaction information on the console.

To get the information when the transaction is completed, the method onTransactionCompleted is set to the TransactionCompleted event of the ambient transaction.

Then a new Student object is created and written to the database by calling the StudentData.AddStudent method. With ambient transactions, it is not necessary to pass a Transaction object to this method because the SqlConnection class supports ambient transactions and automatically enlists it with the connection. Then the Complete method of the TransactionScope class sets the success bit. With the end of the using statement, the TransactionScope is disposed, and a commit is done. If the Complete method is not invoked, the Dispose method aborts the transaction:

> NOTE If an ADO.NET connection should not enlist with an ambient transaction, you can set the value Enlist=false with the connection string.

```
static void TransactionScope()
{
    using (var scope = new TransactionScope())
    {
        Transaction.Current.TransactionCompleted +=
            OnTransactionCompleted;

        Utilities.DisplayTransactionInformation("Ambient TX created",
```