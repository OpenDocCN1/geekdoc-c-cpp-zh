![](bbox=[0.356, 0.096, 0.596, 0.376])

# FIGURE 6.40: The Renamed Reference Entry

# LISTING 6.26: Calling the Primes Client

```
```csharp
private void cmdGet_Click(object sender, EventArgs e)
{
    Primes.Primes refPrimes = new Primes.Primes();

    lblFloorPrime.Text =
        refPrimes.GetFloorPrime(
            int.Parse(txtTarget.Text).ToString());
}
```
```

We have already seen how much SOAP text had to be transmitted to submit the one integer to the service and receive back the one prime. Our second form creates an instance of the DataSupplier class and retrieves the data set by calling its GetNorthwindData method. The Categories table from the data set is assigned to the data grid's DataSource property. The code, shown in Listing 6.27, is even simpler than that for the first form, but the number of bytes transmitted between client and server is much greater, as we already know. Figure 6.31 shows the results.

# LISTING 6.27: Calling the DataSupplier Client

```
```csharp
private void FormData_Load(object sender, EventArgs e)
{
    DataSupplier.DataSupplier refDataSupplier =
        new DataSupplier.DataSupplier();
```
```