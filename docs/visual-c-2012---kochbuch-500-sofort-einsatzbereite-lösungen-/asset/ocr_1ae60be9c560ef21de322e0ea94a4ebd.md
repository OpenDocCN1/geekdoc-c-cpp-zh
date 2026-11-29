Der angezeigte Dialog:

![](bbox=[0.117, 0.156, 0.672, 0.406])

Aus der zweiten ComboBox lesen wir die DPI-Zahl ab:

```
int dpi = Convert.ToInt16(comboBox2.SelectedItem);
```

Je nach Auswahl in der ersten ComboBox weisen wir die Farbauswahl zu:

```
switch (comboBox1.SelectedIndex)
{
case 0:
Scanner.Items[1].Properties["Current Intent"].set_Value(4);
break;
case 1:
Scanner.Items[1].Properties["Current Intent"].set_Value(2);
break;
default:
Scanner.Items[1].Properties["Current Intent"].set_Value(1);
break;
}
```

ÜBERgeben wird diese Information über die Properties-Collection des ersten Items. Gleiches trifft auch auf die anderen Scan-Optionen zu:

Dots per inch.Horizontal:

```
Scanner.Items[1].Properties["Horizontal Resolution"].set_Value(dpi);
```

Dots per inch.Vertikal:

```
Scanner.Items[1].Properties["Vertical Resolution"].set_Value(dpi);
```

Linke obere Ecke für den Scanbereich:

```
Scanner.Items[1].Properties["Horizontal Start Position"].set_Value(0);
Scanner.Items[1].Properties["Vertical Start Position"].set_Value(0);
```