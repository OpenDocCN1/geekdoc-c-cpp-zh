
HINWEIS: Strukturvariablen kann man durchaus als Vorläufer der Objekte bezeichnen. Wer ihre Verwendung beherrscht, dem wird auch der Übergang zur OOP (Objektorientierte Programmierung) nicht schwer fallen.

### Oberfläche

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_61_0.png)

Die obige Abbildung zeigt die Laufzeitansicht der aus drei TextBoxen, einer CheckBox und mehreren Labels und Buttons bestehenden Bedienoberfläche.

### Quellcode

```csharp
public partial class Form1 : Form
{
    ...

    Die Struktur definieren:
    private struct Person
    {
        public string vorName, Nachname;
        public DateTime geburt;
        public bool student;
    }

    Einige globale Variablen:
    private const int pmax = 10;       // maximale Anzahl Personen
    private Person[] pliste = new Person[pmax]; // statisches Array aus Strukturvariablen
    private int pos = 1;               // Positionszähler

    Die Methode zum Anzeigen eines Datensatzes:
    private void anzeigen()
    {
        label1.Text = pos.ToString();
        textBox1.Text = pliste[pos].vorName;
        textBox2.Text = pliste[pos].Nachname;
        textBox3.Text = pliste[pos].geburt.ToShortDateString(); // Typkonvertierung beachten!
        checkBox1.Checked = pliste[pos].student;
    }
}
```

### Die Methode zum Speichern eines Datensatzes:

```csharp
private void speichern()
{
    pliste[pos].vorName = textBox1.Text;
    pliste[pos].Nachname = textBox2.Text;
    pliste[pos].geburt = Convert.ToDateTime(textBox3.Text); // Typkonvertierung beachten!
    pliste[pos].student = checkBox1.Checked;
}
```

### Beim Laden des Formulars wird die Anzeige mit Anfangswerten initialisiert:

```csharp
private void Form_Load(object sender, System.EventArgs e)
{
    label1.Text = "";
    textBox1.Text = "";
    textBox2.Text = "";
    textBox3.Text = "00:00:00";
}
```

### Vorwärts blättern mit der ">"-Schaltfläche:

```csharp
private void button1_Click(object sender, System.EventArgs e)
{
    if (pos < pmax) // Anschlagkontrolle
    {
        speichern();
        pos++;
        anzeigen();
    }
}
```

### Rückwärts blättern mit der "<"-Schaltfläche:

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    if (pos > 1) // Anschlagkontrolle
    {
        speichern();
        pos--;
        anzeigen();
    }
}
...
```

### Test

Nach dem Programmstart (F5) können Sie das leere Personal-Array mit Daten füllen.

> HINWEIS: Die Übernahme in den Speicher erfolgt hier erst nach dem Weiterblättern!

### Bemerkungen

- Der unterste Index eines Arrays ist stets 0! Dieses Feld haben wir aber leer gelassen, damit wir mit dem Feldindex 1 beginnen können.
- Leider sind nach dem Beenden des Programms alle mühselig eingegebenen Personaldaten futsch. In der Praxis werden Sie deshalb diese Daten auf der Festplatte abspeichern, siehe dazu
- R359 Eine sequenzielle Datei lesen und schreiben

## R11 Eine einzelne Spalte aus einer Matrix kopieren

Von einem mehrdimensionalen Array(4, 3) soll die Spalte 2 in ein eindimensionales Array kopiert werden.

### BEISPIEL: Zunächst die falsche Lösung:

```csharp
int[,] a = new int[4, 3];
int[] b = new int[3];
b = a[2]; // das geht leider nicht !!!
```

Leider funktioniert auch System.Array.CopyTo nicht, weil die Elemente [2,0], [2,1] und [2,2] nicht direkt hintereinander im Speicher angeordnet sind:

| [0,0] | [1,0] | [2,0] | [3,0] | [4,0] |
|---|---|---|---|---|
| [0,1] | [1,1] | [2,1] | [3,1] | [4,1] |
| [0,2] | [1,2] | [2,2] | [3,2] | [4,2] |

Man muss also eine Schleife verwenden, um das neue Array zu füllen.

### Oberfläche

Eine kleine ListBox zur Kontrollanzeige des Inhalts der kopierten Spalte soll uns genügen.

### Quellcode

```csharp
public partial class Form1 : Form
{
    ...
}
```

Die folgende Methode liefert ein eindimensionales Integer-Array mit dem Inhalt der Spalte c des übergebenen zweidimensionalen Integer-Arrays a:

```csharp
private int[] getColumn(int[,] a, int c)
{
    int zmax = a.GetLength(1); // Anzahl Zeilen
    int[] b = new int[zmax]; // eindimensionales Array passender Größe

    for (int i = 0; i < zmax; i++)
        b[i] = a[c, i];
    return b;
}
```

Der Aufruf der Methode getColumn erfolgt beim Laden des Formulars:

```csharp
private void Form1_Load(object sender, EventArgs e)
{
}
```

Beispiel-Array mit 3 Zeilen und 4 Spalten erzeugen und initialisieren:

```csharp
int[,] a = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 }, { 10, 11, 12 } };
```

Ziel-Array mit Inhalt der zweiten Spalte von a füllen:

```csharp
int[] b = getColumn(a, 1);
```

Kontrollanzeige:

```csharp
for (int i = 0; i < b.Length; i++)
    ListBox1.Items.Add(b[i].ToString()); // zeigt 4, 5, 6
}
```

### Test

Nach dem Programmstart wird der Inhalt der zweiten Spalte von A in der ListBox ausgegeben:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_64_0.png)

## R12 In einer ArrayList suchen und sortieren

Bei einer ArrayList handelt es sich um eine universell einsetzbare Sammlung (Collection) von Objekten, die vom Namensraum System.Collections bereitgestellt wird.

Das vorliegende Rezept zeigt nicht nur, wie man in der ArrayList sortiert oder sucht, sondern auch wie man deren Inhalt ausliest und in einer ListBox zur Anzeige bringt.

### Oberfläche

Auf dem Startformular Form1 platzieren Sie eine ListBox, eine TextBox und drei Buttons (siehe Laufzeitabbildung am Schluss).

### Quellcode

```csharp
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
        for (int i = 0; i < al.Count; i++)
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

### Absteigend sortieren:

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    al.Reverse();
    ListeAnzeigen(al);
}
```

### Suchen:

```csharp
private int ix = -1; // Index des letztmaligen Vorkommens

private void button3_Click(object sender, System.EventArgs e)
{
    char lf = (char)10; // für Zeilenvorschub
    int i = al.IndexOf(textBox1.Text, ix + 1); // Suche wird ab ix fortgesetzt
    if (i < 0)
    {
        MessageBox.Show("Das Element wurde nicht gefunden" + lf +
        " Suche beginnt wieder von vorn!");
        ix = -1;
        listBox1.SelectedIndex = -1; // Zeilenmarkierung entfernen
    }
    else
    {
        listBox1.SelectedIndex = i; // gefundenes Wort markieren
        ix = i;
    }
}
```

### Test

Die Abbildung zeigt eine erfolgreiche Suche ohne vorheriges Sortieren.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_66_0.png)

Die Ansichten der sortierten Liste:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_67_0.png)

## R13 In einer generischen Liste suchen und sortieren

Generics sind Klassen bzw. Methoden, denen die Typinformationen erst zur Laufzeit zugewiesen werden. Die variablen Datentypen werden in spitzen Klammern unmittelbar nach dem Klassen- bzw. Methodenbezeichner angegeben. Im Namespace `System.Collections.Generic` finden sich zahlreiche generische Klassen, wie z.B. die `List`, welche als Alternative zur altbekannten `ArrayList` infrage kommt.

Unser Beispiel löst das gleiche Problem wie im Vorgängerrezept

- ▶ R12 In einer ArrayList suchen und sortieren

mittels einer generischen `List`.

### Oberfläche

Die Bedienoberfläche entspricht dem Vorgängerrezept.

### Quellcode

Alle Änderungen gegenüber dem Vorgängerrezept sind fett hervorgehoben. Wie Sie sehen, können `ArrayList` und `List` direkt ausgetauscht werden, da sie über dieselben Methoden (`Add`, `Sort`, `Reverse`, `IndexOf`) verfügen.

```csharp
using System.Collections.Generic;
public partial class Form1 : Form
{
    private List<string> gl = null;

    private void Form1_Load(object sender, EventArgs e)
    {
        gl = new List<string>();
        gl.Add("Das");
        gl.Add("ist");
```
