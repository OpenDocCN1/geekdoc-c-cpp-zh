# Variante 1

Bei dieser Variante können wir auf die AddYears-Methode sowie die Month- und Day-Eigenschaften von DateTime-Variablen zurückgreifen.

```
private int calcMonths_(DateTime d1, DateTime d2)
{
    int years = d2.Year - d1.Year;
    DateTime d1 = d1.AddYears(years);
    if (d1 > d2) years--;
    int months = d2.Month - d1.Month;
    if (d2.Day < d1.Day) months--;
    months = (months + 12) % 12 + years * 12;    // Modulo-Division!
    return (months);
}
```

Der Aufruf:

```
private void button1_Click(object sender, EventArgs e)
{
    label3.Text = "Die Differenz beträgt " + calcMonths_1(Convert.ToDateTime(textBox1.Text),
    Convert.ToDateTime(textBox2.Text)).ToString() + " Monate";
}
```

# Variante 2

Diese Variante der calcMonths-Funktion ist vielleicht etwas zeitaufwändiger, dafür aber leichter zu verstehen. Unter Verwendung der AddMonths-Methode addiert man in einer Schleife immer wieder einen Monat zu d1 bis das Zieldatum d2 erreicht ist:

```
private int calcMonths_2(DateTime d1, DateTime d2)
{
    int i = 0;
    do
    {
        d1 = d1.AddMonths(1);
        i++;
    }
    while (d1 <= d2);
    return (i-1);
}
```

Der Aufruf entspricht dem von Variante 1.

# Test

Beide Varianten müssen natürlich zum gleichen Ergebnis führen.