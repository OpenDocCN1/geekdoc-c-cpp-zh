| Property / Method | Description |
| :--- | :--- |
| CurrentTestOutcome | Enables you to determine the outcome of the last test that executed. This is useful inside methods marked as TestCleanup. (See "The Test Attribute Classes.") |
| DataConnection | Enables you to view the connection string used by any data-driven tests. (See "Creating Data-Driven Unit Tests.") |
| DataRow | Enables you to access columns in a row of data when working with data-bound unit tests. (See "Creating Data-Driven Unit Tests.") |
| RequestedPage | Provides access to the Page object for the requested page in an ASP.NET unit test. (See "Unit Testing ASP.NET Pages.") |
| TestRunDirectory, DeploymentDirectory, TestResultsDirectory | The TestRunDirectory gets the path to the top-level directory containing your deployed test files and results. DeploymentDirectory takes you directly to the directory where your test run files are deployed. TestResultsDirectory is a subdirectory of DeploymentDirectory. |
| TestRunResultsDirectory, ResultsDirectory | TestRunResultsDirectory gets the path to the top-level directory where your test results are written. ResultsDirectory is a subdirectory where your actual results are stored. |
| TestName | Enables access to the name of the currently executing test. |
| Writeline() | Use this method to write trace messages from your unit tests to your test results information. |
| AddResultFile | This method allows you to add additional files to the results of your test execution. This is useful if you need these external files to better evaluate your results after execution. |
| BeginTimer() / BdnTimer() | Use these methods to set time information for executing the code called by the unit test. These transaction times can then be output as part of load test results (load testing is an Enterprise feature). |

TABLE 8.1 TestContext Key Properties and Methods

TestContext is not accessible to your code by default. You access TestContext by first defining a field and a property named TestContext. The unit test framework automatically creates an instance of a TestContext object when it runs your tests. It then looks for a TestContext property in your source code. If it finds it, the framework assigns an instance of TestContext to your property. You can then use your property to access information about the executing test context. The following code shows how you might define the TestContext property in a C# unit test.

Click here to view code image

```
private TestContext testContextInstance;
public TestContext TestContext {
    get {
        return testContextInstance;
    }
    set {
        testContextInstance = value;
    }
}
```