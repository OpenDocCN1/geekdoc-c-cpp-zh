```
[TestMethod]
public void ComputeTotalForNegativeQuantity()
{
    Invoice invoice = new Invoice();

    invoice.LineItems.Add(new InvoiceLineItem(
        "Prod 1", 1.75, "First item description", -1));

    Assert.AreEqual(0, invoice.Total,
        "Total invoice not computed correctly.");
}
```