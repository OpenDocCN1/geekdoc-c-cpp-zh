```
private void Form1_KeyUp(object sender,
    KeyEventArgs e)
{
    label1.Text += "Key Code " + e.KeyCode;
    label1.Text += "\nAlt " + e.Alt;
    label1.Text += "\nShift " + e.Shift;
    label1.Text += "\nControl " + e.Control;
    label1.Text += "\nKey Data " + e.KeyData;
    label1.Text += "\nKey Value " + e.KeyValue;
}
```

# Figure 12-19 KeyUp() method

![](bbox=[0.02, 0.36, 0.74, 0.89])

# Figure 12-20 Four executions of KeyDemo program