```
// The DisplayColor method displays the
// name of a color.
private void DisplayColor(Spectrum color)
{
    colorLabel.Text = color.ToString();
}

private void redLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Red);
}

private void orangeLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Orange);
}

private void yellowLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Yellow);
}

private void greenLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Green);
}

private void blueLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Blue);
}

private void indigoLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Indigo); 61 }

private void violetLabel_Click(object sender, EventArgs e)
{
    DisplayColor(Spectrum.Violet);
}
}
```

# Getting an Enumerator's or enum Variable's Integer Value

You cannot assign an enumerator directly to an int variable, but you can convert an enumerator to its underlying integer type by using a cast operator. Here is an example:

```
int value = (int)Day.Friday;
```

This statement declares an int variable named value and initializes it with the integer value of Day.Friday. After this statement executes, value will equal 5. Here is another example:

```
Day workday = Day.Monday;
int value = (int)workday;
```