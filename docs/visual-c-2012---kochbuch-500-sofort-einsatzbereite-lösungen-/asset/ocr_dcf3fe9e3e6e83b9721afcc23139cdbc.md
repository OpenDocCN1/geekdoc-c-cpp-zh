![](bbox=[0.118, 0.118, 0.882, 0.392])

Zur Korrektur von Fehleingaben nutzen wir die Schaltfläche Löschen:

```
protected void Button2_Click(object sender, EventArgs e)
{
    ListBox1.Items.RemoveAt(ListBox1.SelectedIndex);
}
```

HINWEIS: Auf eine Fehlerbehandlung verzichten wir zunächst!

Anschließend beginnt unsere eigentliche Arbeit, wir programmieren die Funktionen für die diversen mathematischen Berechnungen.

# Berechnung des Minimums:

```
private string Minimum(ListItemCollection l)
{
    Single wert = Convert.ToSingle(l[0].Value);
    for (int i = 1; i < l.Count; ++)
    {
        if (Convert.ToSingle(l[i].Value) < wert)
            wert = Convert.ToSingle(l[i].Value);
    }
    return(wert.ToString());
}
```

# Berechnung des Maximums:

```
private string Maximum(ListItemCollection l)
{
    Single wert = Convert.ToSingle(l[0].Value);
    for (int i = 1; i < l.Count; ++)
    {
        if (Convert.ToSingle(l[i].Value) > wert)
            wert = Convert.ToSingle(l[i].Value);
    }
    return(wert.ToString());
}
```