```
[TestMethod()]
[ExpectedException(typeof(InvalidInvoiceException),
"The Invalid Invoice Exception was not thrown.")]
public void Invoice_Is_Valid() {
    //create a bad, new invoice instance to test against
}
```