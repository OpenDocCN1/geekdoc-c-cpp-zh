```
```csharp
// event handler for 16 point RadioButton
private void size16RadioButton_CheckedChanged(
   object sender, EventArgs e)
{
   // change font size to 16
   displayLabel.Font = new Font(displayLabel.Font.Name, 16);
}
// event handler for 20 point RadioButton
private void size20RadioButton_CheckedChanged(
   object sender, EventArgs e)
{
   // change font size to 20
   displayLabel.Font = new Font(displayLabel.Font.Name, 20);
}
// event handler for Hello! RadioButton
private void helloRadioButton_CheckedChanged(
   object sender, EventArgs e)
{
   displayLabel.Text = "Hello!"; // change text to Hello!
}
// event handler for Goodbye! RadioButton
private void goodbyeRadioButton_CheckedChanged(
   object sender, EventArgs e)
{
   displayLabel.Text = "Goodbye!"; // change text to Goodbye!
}
}
}
```
```

![](bbox=[0.12, 0.6, 0.48, 0.74])

![](bbox=[0.52, 0.6, 0.88, 0.74])

![](bbox=[0.12, 0.75, 0.48, 0.89])

![](bbox=[0.52, 0.75, 0.88, 0.89])

Fig. 15.36 | Using TabControl1 to display various font settings. (Part 2 of 2.)