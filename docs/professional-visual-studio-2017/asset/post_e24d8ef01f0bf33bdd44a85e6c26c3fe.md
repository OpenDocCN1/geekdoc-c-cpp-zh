
is used by Visual Studio to enumerate the list of tests that can be executed. The `CurrentStatus_NullPaidUpToDate_TemporaryStatus` method in the `SubscriptionTest` class is marked with the `TestMethod` attribute. Again, the actual name of this method is irrelevant, because Visual Studio uses only the attributes to find tests. However, the method name is used in the various test windows when the test cases are listed, so it is useful for test methods to have meaningful names. This is especially true when reviewing test results.

## Additional Test Attributes

As you have seen, the unit-testing subsystem within Visual Studio uses attributes to identify test cases. A number of additional properties can be set to provide further information about a test case. This information is then accessible either via the Properties window associated with a test case or within the other test windows. This section goes through the descriptive attributes that can be applied to a test method.

## Description

Because test cases are listed by the test method name, a number of tests may have similar names, or names that are not descriptive enough to indicate what functionality they test. The `Description` attribute, which takes a `String` as its sole argument, can be applied to a test method to provide additional information about a test case.

## Owner

The `Owner` attribute, which also takes a `String` argument, is useful for indicating who owns, wrote, or is currently working on a particular test case.

## Priority

The `Priority` attribute, which takes an `Integer` argument, can be applied to a test case to indicate the relative importance of a test case. Though the testing framework does not use this attribute, it is useful for prioritizing test cases when you are determining the order in which failing, or incomplete, test cases are resolved.

## TestCategories

The `TestCategory` attribute accepts a single `String` identifying one user-defined category for the test. Like the `Priority` attribute, the `TestCategory` attribute is essentially ignored by Visual Studio but is useful for sorting and grouping related items together. A test case may belong to many categories but must have a separate attribute for each one.

## WorkItems

The `WorkItem` attribute can be used to link a test case to one or more work items in a work-item tracking system such as Team Foundation Server. If you apply one or more `WorkItem` attributes to a test case, you can review the test case when making changes to existing functionality. You can read more about Team Foundation Server in Chapter 12, “Managing Your Source Code.”

## Ignore

You can temporarily prevent a test method from running by applying the `Ignore` attribute to it. Test methods with the `Ignore` attribute will not be run and will not show up in the results list of a test run.

NOTE You can apply the `Ignore` attribute to a test class as well to switch off all the test methods within it.

## Timeout

A test case can fail for any number of reasons. A performance test, for example, might require a particular functionality to complete within a specified time frame. Instead of the tester writing complex multithreading tests that stop the test case when a particular timeout has been reached, you can apply the `Timeout` attribute to a test case with a timeout value in milliseconds, as shown in the following code. This ensures that the test case fails if that timeout is reached.

## VB

```
<TestMethod()>
<Owner("Mike Minutillo")>
<Description("Tests the functionality of the Current Status Property")>
<Priority(3)>
<Timeout(10000)>
<TestCategory("Financial")>
Public Sub CurrentStatusTest()
    Dim target As Subscription = New Subscription
    Dim actual As Subscription.Status
    actual = target.CurrentStatus
    Assert.AreEqual(Subscription.Status.Temporary, actual, _
        "Subscription.CurrentStatus was not set correctly.")
End Sub
```

## C#

```
[TestMethod()]
[Owner("Mike Minutillo")]
[Description("Tests the functionality of the Current Status Method")]
[Priority(3)]
[Timeout(10000)]
[TestCategory("Financial")]
public void CurrentStatusTest()
{
    Subscription target = new Subscription();
    Subscription.Status actual;
    actual = target.CurrentStatus;
    Assert.AreEqual(Subscription.Status.Temporary, actual,
        "Subscription.CurrentStatus was not set correctly.");
}
```

This snippet augments the original CurrentStatusTest method with some of these attributes to illustrate their usage. In addition to providing additional information about what the test case does and who wrote it, this code assigns the test case a priority of 3 and a category of "Financial". Lastly, the code indicates that this test case should fail if it takes more than 10 seconds (10,000 milliseconds) to execute.

## Unit Tests and Code Lens

Unit tests provide some additional advantage beyond the Code Lens functionality that was described in Chapter 4, “The Visual Studio Workspace.” Figure 10-3 illustrates the code for a unit test as it appears in the code editor when the test class is first opened.

![](img/4b094f2fedf2a850ca45ab75a3c83389_348_0.png)

### FIGURE 10-3

Immediately to the left of the References link is a little blue diamond-shaped icon. The tool tip for the icon indicates that the test has not been run. In actuality, it means that the test hasn’t been run for this session. There is nothing that persists between executions of Visual Studio to indicate that the test might have been run in the past. After the test has been executed, the icon changes. What it changes to depends on the outcome of the test. Figure 10-4 shows the icon when a test has been skipped (such as when an Assert.Inconclusive is executed).

![](img/4b094f2fedf2a850ca45ab75a3c83389_348_1.png)

### FIGURE 10-4

The icon is not just a visual representation of the test’s state. When you click on the icon you see additional details about the test result, as shown in Figure 10-5. This is similar to the information displayed in the Test Explorer (refer to Figure 10-1).

![](img/4b094f2fedf2a850ca45ab75a3c83389_349_0.png)

### FIGURE 10-5

There are two additional links at the bottom of the details pane. You can use the Run link to run the test in regular mode, or you can use the Debug link to run the test in debug mode.

When the test is successful, a green icon displays, as shown in Figure 10-6. The additional details for the test have been updated, although you can easily run or debug the test again.

![](img/4b094f2fedf2a850ca45ab75a3c83389_349_1.png)

### FIGURE 10-6

The Code Lens functionality, as it pertains to unit testing, extends beyond the test class itself. Figure 10-7 contains some of the code that is being tested by the tests written as part of this chapter.

![](img/4b094f2fedf2a850ca45ab75a3c83389_349_2.png)

### FIGURE 10-7

You can see in the code two indicators for how unit tests have performed when calling a particular property or method. The first link, above the PaidUpTo property, indicates that one unit test has invoked the PaidUpTo property and that test passed. The indicator above the `CurrentStatus` property says that only one of the two unit tests that use the `CurrentStatus` property passed. When that indicator is clicked, a list of the tests, both successful and unsuccessful, appears (as shown in Figure 10-8).

![](img/4b094f2fedf2a850ca45ab75a3c83389_350_0.png)

### FIGURE 10-8

## ASSERTING THE FACTS

So far, this chapter has examined the structure of the test environment and how test cases are nested within test classes in a test project. What remains is to look at the body of the test case and review how test cases either pass or fail. (When a test case is generated, you saw that an `Assert.Inconclusive` statement is added to the end of the test to indicate that it is incomplete.) The idea behind unit testing is that you start with the system, component, or object in a known state, and then run a method, modify a property, or trigger an event. The testing phase comes at the end, when you need to validate that the system, component, or object is in the correct state. Alternatively, you may need to validate that the correct output was returned from a method or property. You do this by attempting to assert a particular condition. If this condition is not true, the testing system reports this result and ends the test case. A condition is asserted, not surprisingly, via the `Assert` class. There is also a `StringAssert` class and a `CollectionAssert` class, which provide additional assertions for dealing with `String` objects and collections of objects, respectively.

## The Assert Class

The `Assert` class in the `UnitTesting` namespace, not to be confused
