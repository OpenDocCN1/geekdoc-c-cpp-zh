# Oberfläche

Außer den beiden TextBoxen für die Eingabe der zu vergleichenden Zeichenketten werden noch einige in eine GroupBox eingebetteten RadioButtons, zwei CheckBoxen sowie diverse Labels benötigt (siehe Laufzeitabbildung).

# Quellcode

```
public partial class Form1 : Form
{
    Die Schaltfläche vergleichen:
    private void button1_Click(object sender, EventArgs e)
    {
        string s1 = TextBox1.Text;
        string s2 = TextBox2.Text;
    }
    Vergleich der Objektreferenzen:
    if (radioButton1.Checked)
    {
        if (checkBox2.Checked) s2 = s1;
        if (Object.ReferenceEquals(s1, s2))
            label1.Text = "s1 ist dasselbe Objekt wie s2";
        else
            label1.Text = "s1 und s2 sind unterschiedliche Objekte";
    }
    Bei der von uns verwendeten (überladenen) Version der (statischen) Compare-Methode wird
    neben den beiden zu vergleichenden Zeichenketten auch ein boolescher Parameter übergeben, der
    das Ignorieren der Groß-/Kleinschreibung einschaltet (true) bzw. ausschaltet (false).
    if (radioButton2.Checked)
    {
        int i = String.Compare(s1, s2, checkBox1.Checked);
        switch (i)
        {
            case -1: label1.Text = "s1 ist kleiner als s2 !"; break;
            case 0: label1.Text = "s1 ist gleich s2 !"; break;
            case 1: label1.Text = "s1 ist größer als s2 !"; break;
        }
    }
    Die Equals-Methode der statischen String-Klasse liefert einen booleschen Rückgabewert (zum
    StringComparison-Parameter, siehe Bemerkungen am Schluss):
    if (radioButton3.Checked)
    {
        bool b;
        if (checkBox1.Checked)
            b = String.Equals(s1, s2, StringComparison.InvariantCultureIgnoreCase);
    }
```