![](bbox=[0.12, 0.11, 0.55, 0.25])

# ## R22 Zeitdifferenzen ermitteln

Mit dem TimeSpan-Datentyp kann man genaue Zeitdifferenzen zwischen zwei DatumsWerten ermitteln. Grundlage der Berechnungen ist die Ticks-Eigenschaft (1 Tick = 100 Nanosekunden) von DateTime-Werten, welche die Anzahl von Nanosekunden (!) liefert, die seit dem 1.1.0001 vergangen sind. Diese Ticks-Werte können dann ganz normal addiert oder subtrahiert werden.

# ### Oberfläche

Im Wesentlichen benötigen wir zwei TextBoxen zur Eingabe der beiden Datums-Zeit-Werte, einen Button zum Starten der Berechnung und vier Label zur Anzeige der Ergebnisse in Tagen, Stunden, Minuten und Sekunden (siehe Laufzeitabbildung).

# ### Quellcode

```
```vbnet
public partial class Form1 : Form
{
    ...

    Berechnen der Zeitdifferenz:

    private void button1_Click(object sender, EventArgs e)
    {
        DateTime d1 = Convert.ToDateTime(textBox1.Text);
        DateTime d2 = Convert.ToDateTime(textBox2.Text);
        TimeSpan ts = new TimeSpan(d2.Ticks - d1.Ticks);
        Label1.Text = ts.TotalDays.ToString("0.000");
        Label2.Text = ts.TotalHours.ToString("0.000");
        Label3.Text = ts.TotalMinutes.ToString("0.000");
        Label4.Text = ts.TotalSeconds.ToString();
    }
}
```
```

# ### Test

Wie die folgende Abbildung zeigt, liegen zwischen beiden DatumsWerten exakt 159,010 Tage. Das entspricht 3.816,244 Stunden oder 228.974,650 Minuten oder 13.738.479 Sekunden.