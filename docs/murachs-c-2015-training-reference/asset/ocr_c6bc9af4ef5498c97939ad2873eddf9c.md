# Standard numeric formatting codes

| Code | Format | Description |
| :--- | :--- | :--- |
| C or c | Currency | Formats the number as currency with the specified number of decimal places. |
| P or p | Percent | Formats the number as a percent with the specified number of decimal places. |
| N or n | Number | Formats the number with thousands separators and the specified number of decimal places. |
| F or f | Float | Formats the number as a decimal with the specified number of decimal places. |
| D or d | Digits | Formats an integer with the specified number of digits. |
| E or e | Exponential | Formats the number in scientific (exponential) notation with the specified number of decimal places. |
| G or g | General | Formats the number as a decimal or in scientific notation depending on which is more compact. |

# How to use the ToString method to format a number

| Statement | Example |
| :--- | :--- |
| string monthlyAmount = amount.ToString("c"); | $1,547.20 |
| string interestRate = interest.ToString("p1"); | 2.3% |
| string quantityString = quantity.ToString("n0"); | 15,000 |
| string paymentString = payment.ToString("f3"); | 432.818 |

# How to use the Format method of the String class to format a number

| Statement | Result |
| :--- | :--- |
| string monthlyAmount = String.Format("{0:c}", 1547.2m); | $1,547.20 |
| string interestRate = String.Format("{0:p1}", .023m); | 2.3% |
| string quantityString = String.Format("{0:n0}", 15000); | 15,000 |
| string paymentString = String.Format("{0:f3}", 432.8175); | 432.818 |

# The syntax of the format specification used by the Format method

```
{index:formatCode}
```

# Description

+   * You can include a number after some of the numeric formatting codes to specify the number of decimal places in the result. If the numeric value contains more decimal places than are specified, the result will be rounded using standard rounding. If you don’t specify the number of decimal places, the default is 2.
+   * You can include a number after the D or d formatting code to specify the minimum number of digits in the result. If the integer has fewer digits than are specified, zeros are added to the beginning of the integer.
+   * You can use the Format method of the String class to format two or more values. For more information, see chapter 9.