```
else
{
 TestCaseResult.Result = TestResult.Pass;
}
...
```

+   5. Below the PerformStressTest method, add a public method named GetStressTestResult, which accepts no parameters and returns a TestCaseResult object.
+   Your code should resemble the following code example.

```
...
public class StressTestCase
{
...
 public TestCaseResult GetStressTestResult()
 {
 }
}
...
```

+   6. In the GetStressTestResult method, add code to return a reference to the TestCaseResult member.
+   Your code should resemble the following code example.

```
...
public TestCaseResult GetStressTestResult()
{
 return TestCaseResult;
}
...
```

# Task 5: Override the ToString method to return a custom string representation

+   1. Below the GetStressTestResult method, add the following public method named ToString.

Note: This overrides the ToString method that is inherited from the object type. You will see more about inheritance in a later module.