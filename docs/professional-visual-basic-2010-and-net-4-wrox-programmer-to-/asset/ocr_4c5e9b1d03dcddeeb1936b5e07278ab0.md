Context or from the Test View window). This will compile your solution and execute the tests. With a bit of luck, you should see the icon beside each test switch from Pending, through In Progress, to Passed in the Test Results window (see Figure 7-7).

![](bbox=[0.1, 0.15, 0.7, 0.3])

# FIGURE 7-7

To see a failing test, make a change to the Average method that might reflect a simple, but common logic error:

```
Public Class Stats
    Public Function Average(ByVal ParamArray values() As Double) As Double
        Dim result As Double
        Dim i As Integer
        ' Add up all 1 To values.Count - 1
        sum = values(i)
        Next
        result = sum / values.Count
        Return result
    End Function
End Class
```

> Code snippet from StatsTest

This is a common error: You may forget when a collection is zero-based or one-based. If you build the solution and run all the tests, you will see that two succeed while two fail (see Figure 7-8).

![](bbox=[0.1, 0.63, 0.7, 0.78])

# FIGURE 7-8

The AverageOfKnownRange test is failing because you are no longer adding up all the provided numbers. The error message returned also helps identify this problem. Notice that it includes the message you added to the test method:

> Assert.AreEqual failed. Expected:<5.4>. Actual:<5.5>. Average of 1-10 is not 5.5