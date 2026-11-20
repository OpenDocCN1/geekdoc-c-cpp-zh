Text [Blank]

button1:
Name btnCompute
Text &Compute Geometries

textBox3:
Name txtOutput
BackColor White
Font Courier New, Size 10
MultiLine True
ReadOnly True
ScrollBars Vertical
TabStop False
Text [Blank]

The finished form should look something like this:

![](bbox=[0.3, 0.41, 0.7, 0.71])

I set the width of the big text box so that it would hold 36 characters across. How? At design time, set the Text property to something 36 characters wide and increase the text box width until it fits!

4. Add the two general methods developed earlier (BlankLine and MidLine) for building the data lines:

```
public string BlankLine(int n)
{
    string s = "";
    for (int i = 0; i < n; i++)
    {
    s += " ";
    }
}
```