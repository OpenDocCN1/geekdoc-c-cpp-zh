the value from the mostRecentMeasure field. If the current units are imperial, return the result of multiplying the mostRecentMeasure field by 25.4. Your code should resemble the following code example.

```
public decimal MetricValue()
{
    decimal metricMostRecentMeasure;
    if (unitsToUse == Units.Metric)
    {
        metricMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    }
    else
    {
        // Imperial measurements are in inches.
        // Multiply imperial measurement by 25.4 to convert from
        // inches to millimeters.
        // Convert from an integer value to a decimal.
        decimal decimalImperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 25.4M;
        metricMostRecentMeasure =
            decimalImperialValue * conversionFactor;
    }
    return metricMostRecentMeasure;
}
```

Note: This code performs the process of converting from imperial to metric step by step. You can perform this conversion in a single statement as shown below. However, you should consider that code should be as self-documenting as possible so that it can be maintained more easily.

```
public decimal MetricValue()
{
    return (unitsToUse == units.Metric) ?
        (decimal)mostRecentMeasure :
        (decimal)mostRecentMeasure * 25.4M;
}
```

15. Locate the ImperialValue method, and then remove the default method body that Visual Studio inserts, which throws a NotImplementedException exception. Add code to check the current units and, if they are imperial, return