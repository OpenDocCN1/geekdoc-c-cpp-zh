# Quellcode

```
public partial class Form1 : Form
{
    ...
```

Im Validating-Event der ersten TextBox wird der Namen überprüft:

```
private void textBox1_Validating(object sender, System.ComponentModel.CancelEventArgs e)
{
    if (textBox1.Text == "")
    {
        MessageBox.Show("Geben Sie einen Namen ein!");
        e.Cancel = true;
    }
}
```

Das Geburtsdatum überprüfen:

```
private void textBox2_Validating(object sender, System.ComponentModel.CancelEventArgs e)
{
    DateTime d;
    try
    {
        d = Convert.ToDateTime(textBox2.Text);
    }
    catch
    {
        MessageBox.Show("Geben Sie ein gültiges Datum ein!");
        e.Cancel = true;
    }
}
```

Das Gehalt überprüfen:

```
private void textBox3_Validating(object sender, System.ComponentModel.CancelEventArgs e)
{
    decimal d;
    try
    {
        d = Convert.ToDecimal(textBox3.Text);
        if (d < 100)
        {
            MessageBox.Show("Geben Sie Betrag größer 100 € ein!");
            e.Cancel = true;
        }
    }
    catch
    {
        MessageBox.Show("Geben Sie einen gültigen Betrag ein!");
        e.Cancel = true;
    }
}
```