+   c. The value of the **Temperature** property is greater than or equal to the **temperatureStart** parameter value.
+   d. The value of the **Temperature** property is less than or equal to the **temperatureEnd** parameter value.
+   e. The value of the **AppliedStress** property is greater than or equal to the **appliedStressStart** parameter value.
+   f. The value of the **AppliedStress** property is less than or equal to the **appliedStressEnd** parameter value.
+   g. The value of the **Deflection** property is greater than or equal to the **deflectionStart** parameter value.
+   h. The value of the **Deflection** property is less than or equal to the **deflectionEnd** parameter value.

Your code should resemble the following code example.

```
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
    IEnumerable<TestResult> query =
        from result in stressData
        where result.TestDate >= dateStart &&
        result.TestDate <= dateEnd &&
        result.Temperature >= temperatureStart &&
        result.Temperature <= temperatureEnd &&
        result.AppliedStress >= appliedStressStart &&
        result.AppliedStress <= appliedStressEnd &&
        result.Deflection >= deflectionStart &&
        result.Deflection <= deflectionEnd &&
        orderby result.TestDate
        select result;
}
```

3. At the end of the method, return the query object.

Your code should resemble the following code example.

```
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
```