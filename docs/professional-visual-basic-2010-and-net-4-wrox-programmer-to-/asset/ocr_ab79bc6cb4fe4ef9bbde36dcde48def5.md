Similarly, the AverageOfMaxValuesIsInfinity test fails because you are only adding the first Double.MaxValue to the calculation, so no overflow occurs.

Change the code back to use the appropriate index and click the Run button in the Test Results window. By default, it will run only the checked tests. In this case, that means the two failing tests. You should now see the two tests pass.

# Testing Data Access Code

While testing a class like the Foo.Math.Stats class shown earlier is relatively straightforward, other classes are less easy to test. Many classes require extensive setup or preparation before they can be used, or rely on additional code whose scope is beyond testing. The most common example is testing data access code. If you want to test against an actual database, you have a problem: After your tests are written, you must then create a database, put enough data in it to be representative of a “real” test, and then create the classes necessary to access that database. Changes to this test database may affect the results of the tests, particularly over time. In other words, it creates a great deal of work to get from your original tests to something that approaches a working system.

Several techniques have been developed to work around this issue and still enable you to test your applications. This section looks at two of the more common techniques:

+   - Using a test database with a known state
+   - Using an interface with a fake test implementation

# Initialization/Cleanup

Obviously, the best way to test data access code is to have it actually attempt to access a database. However, over time, the changes made to the database may affect the results of the tests. Therefore, it is best if the database is always in a known state at the beginning of the test run, and then reset at the end. Where should you add this code to your tests? Fortunately, the unit testing framework includes additional attributes you can add to the class containing your tests to cause the methods to act before and after your tests, as described in Table 7-4.

# TABLE 7-4: Test Class Attributes

| ATTRIBUTE | DESCRIPTION |
|---|---|
| ClassInitialize | A method marked with this attribute will be run when the test class itself is initialized, before any tests have run. This attribute must be applied to a Shared routine. |
| ClassCleanup | A method marked with this attribute will be run at the end of the test run, after all tests have completed. This is typically used to clean up any items created in the ClassInitialize method. The attribute must be applied to a Shared routine. |
| TestInitialize | A method marked with this attribute will be run before each test. This can be useful to refresh any values, or to prepare a variable for the test. |
| TestCleanup | A method marked with this attribute will be run after each test, typically to clean up something created during the TestInitialize, or that may have been affected by the test itself. |

When working with a test database, these four attributes enable you to create a brand-new database populated with known data either at the beginning of the test run or just before (or after) each test. This means that your tests will always run with a database with known data, so the tests will act reliably.