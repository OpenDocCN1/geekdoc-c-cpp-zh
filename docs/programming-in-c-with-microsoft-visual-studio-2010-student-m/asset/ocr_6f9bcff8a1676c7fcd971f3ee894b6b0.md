| Material enumeration value | <selectedCrossSection> string |
|---|---|
| CrossSection.IBeam | I-Beam |
| CrossSection.Box | Box |
| CrossSection.ZShaped | Z-Shaped |
| CrossSection.CShaped | C-Shaped |

Your code should resemble the following code example.

```
... switch (selectedCrossSection)
{
    case CrossSection.IBeam:
        selectionStringBuilder.Append("Cross-section: I-Beam, ");
        break;
    case CrossSection.Box:
        selectionStringBuilder.Append("Cross-section: Box, ");
        break;
    case CrossSection.ZShaped:
        selectionStringBuilder.Append("Cross-section: Z-Shaped, ");
        break;
    case CrossSection.CShaped:
        selectionStringBuilder.Append("Cross-section: C-Shaped, ");
        break;
}
...
```

4. Add a final switch statement to evaluate the selectedTestResult member. In the switch statement, add case statements for each potential value of the TestResult enumeration. In each case statement, add code to append the text Result: <selectedTestResult> to the selectionStringBuilder object. Substitute the text "<selectedTestResult>" in this string with the corresponding value for the selectedTestResult variable that is shown in the following table.

| Material enumeration variable | <selectedTestResult> string |
|---|---|
| TestResult.Pass | Pass |
| TestResult.Fail | Fail |