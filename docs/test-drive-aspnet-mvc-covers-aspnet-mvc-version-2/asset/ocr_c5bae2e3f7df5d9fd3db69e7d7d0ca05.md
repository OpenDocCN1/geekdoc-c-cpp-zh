```
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    AssertIsAuthorized(typeof (TodoController));
}

private static void AssertIsAuthorized(ICustomAttributeProvider type)
{
    Assert.IsTrue(type.GetCustomAttributes(false).
        Any(o => o.GetType() == typeof (AuthorizeAttribute)));
}
```

While refactoring the assertion into a method, we introduced a parameter to replace the typeof(todoController) and made it reusable for other controllers. We gave it the type ICustomerAttributeProvider to ensure that only types with attributes assigned to them are passed in.

The next step is to move the method into its own class. We create the class TestHelper in a new folder called Helper. Then we’ll use ReSharper to move the method there. ReSharper has the shortcut F6 for the Move refactoring. The gotcha with the ReSharper Move refactoring is that the member must be static.

```
Download controllers/TodoControllerTest.cs

Line 1
1 //Inside TodoControllerTest.cs
.
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    TestHelper.AssertIsAuthorized(typeof (TodoController));
}
.
//Inside TestHelper.cs
namespace Test.Unit.Helper
{
    public class TestHelper
    {
        public static void AssertIsAuthorized(ICustomAttributeProvider type)
        {
            Assert.IsTrue(type.GetCustomAttributes(false).
                Any(o => o.GetType() == typeof (AuthorizeAttribute)));
        }
    }
}
```

Notice how in 5 we call our new TestHelper’s static method AssertIsAuthorized(CustomAttributeProvider type). Thanks to this refactoring, we will now be able to use this for all future authorization tests of controllers.