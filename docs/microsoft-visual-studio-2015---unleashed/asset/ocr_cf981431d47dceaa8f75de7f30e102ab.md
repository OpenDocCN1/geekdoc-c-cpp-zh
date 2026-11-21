| Attribute | Description |
|---|---|
| ExpectedException | Used to indicate that a certain exception is supposed to be thrown by the code called within the test method. This type of test method is considered successful if the given exception type is received as part of the test execution; otherwise, the test fails. This capability is useful for testing expected error conditions in your code. (See “Testing Your Exceptions.”) |
| HostType | Used if you want to override the default test host (Visual Studio). In most test scenarios, you do not need to use this attribute. If, however, you write tests to run in another host process (such as ASP.NET), you can use this attribute (along with UrlToTest and AspNetDevelopmentServerHost). |
| Ignore | Added to a TestMethod to indicate that method should not be run by the test execution host. |
| TestClass | Used to indicate that a given class is a test class that contains one or more unit tests (test methods). |
| TestCleanup | Used to indicate a method that should be run once after each test method is executed. You can use this method to do any cleanup after each test method runs in a given test class. Cleanup at the class level can be done via the ClassCleanup attribute. |
| TestInitialize | Used to indicate that a given method should be run once before each test method is executed. This capability is useful if you need to reset the system state before each test method within a given test class. If you only need to initialize for all the methods in a given test class, use ClassInitialize. |
| TestProperty | Used to define a property (name and value pair) attribute to a test method. This property information can be read inside the code of the test method. |
| TestMethod | Used to decorate a method as a unit test inside a test class. Test methods must have no return value (void). They succeed or fail based on error conditions and assertions. Test methods cannot take parameters because the host cannot pass parameters to the method. There are ways to simulate parameters, however. See “Creating Data-Driven Unit Tests” for more information. |
| Timeout | Used to indicate a timeout (in milliseconds) for a given test method. If the test exceeds this timeout period, it is stopped and considered failed. |

# TABLE 8.2 Visual Studio Test Attribute Classes

You can see from Table 8.2 that a number of attribute classes give you control over your unit tests. Figure 8.8 shows our InvoiceTests unit test class with a few additions. We have created a TestContext instance. We have also stubbed out code for initializing the test class and cleaning up following the test run. The next step is to write code inside each of these test methods.