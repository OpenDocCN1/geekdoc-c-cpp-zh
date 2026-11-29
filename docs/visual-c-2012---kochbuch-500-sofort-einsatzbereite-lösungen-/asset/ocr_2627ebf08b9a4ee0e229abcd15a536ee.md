# Quellcode

```
public partial class Form1 : Form
{
    ...
    private void timer1_Tick(object sender, EventArgs e)
    {
        int uWert = (int)numericUpDown1.Value;
        int oWert = (int)numericUpDown2.Value;
        if (oWert >= uWert)
        {
            System.Random rnd = new System.Random();
            int z = rnd.Next(uWert, oWert + 1);
            label1.Text = z.ToString();
        }
        else label1.Text = String.Empty;
    }
}
```

# Test

Nach Programmstart ändern sich die Zufallszahlen zwischen beiden Grenzwerten im Sekundentakt.

![](bbox=[0.11, 0.54, 0.43, 0.7])

# Bemerkungen

+   Der Next-Methode eines Random-Objekts werden in unserem Beispiel die beiden Bereichsgrenzen als Parameter übergeben, wobei die erzeugte Zufallszahl größer oder gleich dem unteren Grenzwert, aber kleiner als der obere Grenzwert ist. Zwei weitere Überladungen der Next-Methode erlauben die Übergabe des oberen Grenzwerts als einzigen Parameter (der untere Grenzwert ist 0) oder einen parameterlosen Aufruf (es wird der gesamte positive Integer-Bereich ausgeschöpft).

+   Eine komfortableres Beispiel finden Sie unter

+   R287 Einen grafischen Würfel programmieren