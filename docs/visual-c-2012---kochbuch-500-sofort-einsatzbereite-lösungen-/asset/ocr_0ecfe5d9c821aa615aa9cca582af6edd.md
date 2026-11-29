```
XElement xe = (XElement)Aktuell.FirstNode;
if (xe != null)
{
    Aktuell = xe;
    label1.Text = Aktuell.Name.ToString();
}
else MessageBox.Show("Kein Unterelement vorhanden");
listBox1.Items.Clear();
foreach (XElement x in Aktuell.Elements())
    listBox1.Items.Add(x.Name.ToString());
}
```

Den ersten Knoten der aktuellen Ebene ermitteln:

```
private void button6_Click(object sender, EventArgs e)
{
    try
    {
        XElement xe = (XElement)Aktuell.Parent.FirstNode;
        Aktuell = xe;
        label1.Text = Aktuell.Name.ToString();
        listBox1.Items.Clear();
        foreach (XElement x in Aktuell.Elements())
            listBox1.Items.Add(x.Name.ToString());
    }
    catch
    {
    }
}
```

Den folgenden Knoten der gleichen Ebene bestimmen:

```
private void Button3_Click(object sender, EventArgs e)
{
    XElement xe = (XElement)Aktuell.NextNode;
    if (xe != null)
    {
        Aktuell = xe;
        label1.Text = Aktuell.Name.ToString();
    }
    else MessageBox.Show("Kein Nachfolger vorhanden");
    listBox1.Items.Clear();
    foreach (XElement x in Aktuell.Elements())
        listBox1.Items.Add(x.Name.ToString());
}
```

Den vorhergehenden Knoten der gleichen Ebene ermitteln:

```
private void Button2_Click(object sender, EventArgs e)
{
}
```