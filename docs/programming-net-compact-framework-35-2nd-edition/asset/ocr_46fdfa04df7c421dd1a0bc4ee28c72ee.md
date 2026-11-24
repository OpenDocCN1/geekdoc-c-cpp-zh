Customers data table. Every customer whose CustomerId starts with the letter A will have “***” injected into the start of his CustomerName field. This code appears in Listing 8.11.

# LISTING 8.11: The Data Modification Routine

```
```csharp
private void mitemModifyData_Click(object sender,
    EventArgs e)
{
    Cursor.Current = Cursors.WaitCursor;
    foreach (NorthwindDataSet.CustomersRow rowCustomer
        in dsNorthwind.Customers)
    {
        if (rowCustomer.CustomerID.StartsWith("A"))
        {
            rowCustomer.CompanyName =
                "*** " + rowCustomer.CompanyName;
        }
    }
    daptCust.Update(dsNorthwind.Customers);
    Cursor.Current = Cursors.Default;
}
```
```

Listing 8.12 shows the routine for doing the synchronization of our changes with the server’s data store, via the service. It is well annotated. Any class name that contains the word Cust was written by one of the wizards that we walked through. Any class name that contains the word Sync, but not the word Cust, is defined in one of the Microsoft.Synchronization libraries that the project references.

# LISTING 8.12: The Data Synchronization Routine

```
```csharp
private SyncStatistics SyncCustomers()
{
    SyncStatistics syncStats;
    try
    {
        // Create a proxy object for the sync service.
        // Use it to create a generic proxy object.
        ServerSyncProviderProxy prxCustSync =
            new ServerSyncProviderProxy(
            new CustCacheSyncServiceClient());
        // Create the sync agent
        // for the Customer table.
        // Assign the proxy table to it.
        // Set it for bi-directional sync.
        CustCacheSyncAgent syncAgent =
            new CustCacheSyncAgent();
```
```