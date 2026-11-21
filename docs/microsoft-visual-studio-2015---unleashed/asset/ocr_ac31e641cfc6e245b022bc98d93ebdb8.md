```
[TestMethod]
[DataMethod ("Microsoft.VisualStudio.TestTools.DataSourc
"InvoiceTestData.csv", "InvoiceTestData#csv",
DataAccessMethod.Sequential)]
[DeploymentItem("InvoiceTestData.csv")]
public void ComputeLineItemsTest()
{
    //arrange --------------------------------------
    string name =
    Convert.ToString(TestContext.DataRow[0]);
    string desc =
    Convert.ToString(TestContext.DataRow[1]);
    short qty =
    Convert.ToInt16(TestContext.DataRow[2]);
    double price =
    Convert.ToDouble(TestContext.DataRow[3]);

    double expected = qty * price;

    //act
    InvoiceLineItem line = new InvoiceLineItem(name,
    price, desc, qty);
    double actual = line.Total;

    //assert ---------------------------------------
    Assert.AreEqual(expected, actual, "Line total is
    incorrect.");
}
```

Figure 8.9 shows the results of newly minted unit tests. Notice the data-driven unit tests are executed once for every row in the data source CSV file.