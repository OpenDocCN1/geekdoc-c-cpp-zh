```
internal static string
regexpCustomerID = @"^(([A-Z]([5]))$*",
regexpUserName =
@"^[a-zA-Z]+(([ \\.\\_\\-]?[a-zA-Z ])?[a-zA-Z]*)*$";
```

We are indebted to www.RegExpLib.com and one of its contributors, Hayk A, for providing the source of these expressions. Setting a read-write property value is now a matter of calling the appropriate helper routine, as illustrated by the code excerpt from the Order class shown in Listing 7.11.

# LISTING 7.11: Calling Our Helper Routine to Set Customer ID Values

```
private string _CustomerID, _originalCustomerID;
public string CustomerID
{
    get
    {
        return _CustomerID;
    }
    set
    {
        OrderEntryData.SetStringProperty("CustomerID",
            value.Trim(),
            OrderEntryData.regexpCustomerID,
            ref this._CustomerID,
            ref this._originalCustomerID,
            ref this.objectState);
    }
}

private DateTime _OrderDate, _originalOrderDate;
public DateTime OrderDate
{
    get
    {
        return _OrderDate;
    }
    set
    {
        OrderEntryData.SetValueProperty("OrderDate",
            value,
            DateTime.Today.AddYears(-20),
            DateTime.Today,
            ref this._OrderDate,
            ref this._originalOrderDate,
            ref this.objectState);
    }
}
```