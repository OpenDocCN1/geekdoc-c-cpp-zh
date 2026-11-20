```
```csharp
}
else if (e.KeyChar == '.')
{
    // allow only one
    if (txtDiameter.Text.IndexOf(".") == -1)
    {
        e.Handled = false;
    }
    else
    {
        e.Handled = true;
    }
}
else if ((int)e.KeyChar == 13)
{
    // enter key - click on compute button
    btnCompute.PerformClick();
    e.Handled = false;
}
else
{
    e.Handled = true;
}
}
```
```

6. Use this code in the btnCompute Click to compute the values using the general method in the code module: private void btnCompute_Click(object sender, EventArgs e) {

```
```csharp
// check for valid number
if (txtDiameter.Text == "")
{
    return;
}
double[] info = new double[2];
double d = Convert.ToDouble(txtDiameter.Text); info = CircleGeometry(d);
txtCircumference.Text = String.Format("{0:f2}", info[0]); txtArea.Text = String.Format("{0:f2}", info[1]); }
```
```

7. Save the application (saved in Example 6-3 folder in LearnVCS\VCS Code\Class 6 folder). Run the