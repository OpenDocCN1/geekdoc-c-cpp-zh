Adding a data source modifies the testing code. With a data source, the test class is annotated with the DeploymentItem attribute (if a CSV or XML file is used), and with dataSource and DataBinding attributes:

```
[DeploymentItem("webloadtestproject\\EmailTests.csv",
    "webloadtestproject")]
[DataSource("Microsoft.VisualStudio.TestTools.DataSource.CSV",
    "|DataDirectory|\\webloadtestproject\\EmailTests.csv",
    Microsoft.VisualStudio.TestTools.DataAccessMethod.Sequential,
    Microsoft.VisualStudio.TestTools.WebTesting.DataBindingSelectColumns
    ("EmailDataSource.EmailTests#csv", "EmailDataSource.EmailTests#csv",
    "EmailDataSource.EmailTests#csv", "sampleTest#com",
    "EmailDataSource.EmailTests#csv", "sampleTest#com")]
public class NavigateAndRegister : WebTest
{
    // ...
}
```

Now, in the code the data source can be accessed using the Context property of the WebTest that returns a WebTestContext to access the required data source via an index:

```
request&lt;Body.FormParameters.Add("Mail",
    this.Context["EmailDataSource.EmailTests#csv.sampleTest#com"].ToString()));
```

# Running the Web Test

With the tests in place, the testing can start. You can run—and debug—the test directly from the Web Test Editor. Remember to start the web application before you start the test. When you run the test from the Web Test Editor, you can see the resulting web pages as well as the detail information about requests and responses as shown in Figure 28-14.

![](bbox=[0.145, 0.535, 0.935, 0.925])

FIGURE 28-14