# R12 In einer ArrayList suchen und sortieren

Bei einer ArrayList handelt es sich um eine universell einsetzbare Sammlung (Collection) von Objekten, die vom Namensraum System.Collections bereitgestellt wird.

Das vorliegende Rezept zeigt nicht nur, wie man in der ArrayList sortiert oder sucht, sondern auch wie man deren Inhalt ausliest und in einer ListBox zur Anzeige bringt.

# Oberfläche

Auf dem Startformular Form1 platzieren Sie eine ListBox, eine TextBox und drei Buttons (siehe Laufzeitabbildung am Schluss).

# Quellcode

```
using System.Collections;

public partial class Form1 : Form
{
    ...

    private ArrayList al = null;

    ...

    Nach Programmstart wird die ArrayList erzeugt, mit Werten gefüllt und angezeigt:
    private void Form1_Load(object sender, EventArgs e)
    {
        al = new ArrayList(); al.Add("Das"); al.Add("ist"); al.Add("ein"); al.Add("Test");
        al.Add("mit"); al.Add("der"); al.Add("ArrayList"); al.Add("Das"); al.Add("ist");
        al.Add("ok.");

        ListeAnzeigen(al);
    }

    Die Routine zur Anzeige des Inhalts in der ListBox:
    private void ListeAnzeigen(ArrayList al)
    {
        listBox1.Items.Clear();
        for (int i = 0; i < al.Count; ++)
            listBox1.Items.Add(al[i]);
    }

    Aufsteigend sortieren:
    private void button1_Click(object sender, System.EventArgs e)
    {
        al.Sort();
        ListeAnzeigen(al);
    }
}
```