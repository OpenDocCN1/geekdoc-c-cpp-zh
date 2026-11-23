# TABLE 2-3: Memory Allocation for Real Number Types

| TYPE | ALLOCATED MEMORY | NEGATIVE RANGE | POSITIVE RANGE |
| :--- | :--- | :--- | :--- |
| Single | 4 bytes | –3.402823E38 to –1.401298E-45 | 1.401298E-45 to 3.402823E38 |
| Double | 8 bytes | –1.79769313486231E308 to –4.94065645841247E-324 | 4.94065645841247E-324 to 1.79769313486232E308 |
| Currency | Obsolete | — | — |
| Decimal | 16 bytes | –79228162514264337593543950335 to 0.0000000000000000000000000001 | 0.0000000000000000000000000001 to 79228162514264337593543950335 |

# Single

The Single type contains four bytes of data, and its precision can range anywhere from 1.401298E-45 to 3.402823E38 for positive values and from –3.402823E38 to –1.401298E-45 for negative values.

It can seem strange that a value stored using four bytes (like the Integer type) can store a number that is larger than even the Long type. This is possible because of the way in which numbers are stored; a real number can be stored with different levels of precision. Note that there are six digits after the decimal point in the definition of the Single type. When a real number gets very large or very small, the stored value is limited by its significant places.

Because real values contain fewer significant places than their maximum value, when working near the extremes it is possible to lose precision. For example, while it is possible to represent a Long with the value 9223372036854775807, the Single type rounds this value to 9.223372E18. This seems like a reasonable number to take, but it isn’t a reversible action. The following code demonstrates how this loss of precision and data can result in errors. To run it, a sub called Precision is added to the ProVB_VS2010 project and called from the Click event handler for the ButtonTest control:

```
Private Sub Precision()
    Dim s As Long = Long.MaxValue
    Dim s As Single = Convert.ToSingle(l)
    TextBox1.Text = l & Environment.NewLine
    TextBox1.Text = s & Environment.NewLine
    s = Convert.ToSingle(s)
    l = Convert.ToInt64(s)
    TextBox1.Text = l & Environment.NewLine
End Sub
```

The code creates a Long that has the maximum value possible, and outputs this value. Then it converts this value to a Single and outputs it in that format. Next, the value 100000000000000 is truncated from the Single using the syntax, which is similar to Single value back to a Long. Finally, the code assigns the Single value back to the Long and outputs both the Long and the difference between the original value and the new value. The results, shown in Figure 2-5, probably aren’t consistent with what you might expect.

The first thing to notice is how the values are represented in the output based on type. The Single value actually uses an exponential display instead of displaying all of the significant digits. More important, as you can see, the result of what is stored in the

![](bbox=[0.655, 0.715, 0.935, 0.915])