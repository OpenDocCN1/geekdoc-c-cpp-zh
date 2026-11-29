
Nach dem OK ist in der Entwurfsansicht bereits das "geerbte" Formular zu sehen. Die blauen Tags deuten auf dessen Herkunft hin:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_0.png)

Im Projektmappen-Explorer entdecken Sie neben der neu hinzugekommenen Form2.cs auch einen neu hinzugekommenen Verweis auf den Namespace FirmaLibrary:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_1.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_161_2.png)

Da wir das standardmäßig angelegte Startformular Form1.cs nicht brauchen, löschen wir es im Projektmappen-Explorer Form1.cs (über Kontextmenü).

Wenn Sie jetzt mit F5 kompilieren wollen, erhalten Sie eine Fehlermeldung, da das Startformular Form1 nicht mehr vorhanden ist. Öffnen Sie im Projektmappen-Explorer die Datei Program.cs und ändern Sie innerhalb der Main-Methode den Aufruf ...

```
Application.Run(new Form1());
```

... in

```
Application.Run(new Form2());
```

## Oberfläche ergänzen

Wir haben von KundenForm ja nicht nur die TextBoxen und Labels geerbt, sondern auch die drei Methoden clearTextBoxes, getTextBoxes und setTextBoxes, die wir jetzt testen wollen. Zoomen Sie deshalb Form2 auf und fügen Sie noch vier Buttons und eine ListBox hinzu:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_162_0.png)

## Quellcode

Beim bereits vorhandenen Quellcode fällt auf, dass anstatt von der Klasse Form jetzt von FirmaLibrary.KundenForm geerbt wird.

> HINWEIS: In der Vererbungshierarchie hat sich die Klasse FirmaLibrary.KundenForm zwischen Form2 und Windows.Forms.Form geschoben!

```
public partial class Form2 : FirmaLibrary.KundenForm
{
    ...
}
```

Ein String-Array kapselt die Werte der Eingabemaske:

```
private string[] values;
```

Über die Schaltfläche Löschen testen wir die clearTextBoxes-Methode der Basisklasse:

```
private void button3_Click(object sender, EventArgs e)
{
    this.clearTextBoxes();
}
```

Die Schaltfläche =>" dient zum Testen der geerbten getTextBoxes-Methode. Zur Kontrolle wird der zurückgegebene Inhalt des String-Arrays in der ListBox angezeigt:

```
private void button1_Click(object sender, EventArgs e)
{
}
```

Das String-Array wird gefüllt:

```
values = this.getTextBoxes();
for (int i = 0; i < values.Length; i++)
    listBox1.Items.Add(values[i].ToString());
if (values[0] == "")
    MessageBox.Show("Geben Sie einen Kunden-Code ein!");
}
```

Schließlich testen wir über die "<=>"-Schaltfläche die umgekehrte Richtung, d.h. die geerbte Methode setTextBoxes.

```
private void button2_Click(object sender, System.EventArgs e)
{
    this.setTextBoxes(values); // füllt die Textboxen
    listBox1.Items.Clear();
}
...
```

## Test

Was Sie eingeben ist völlig Wurst, weil es sich hier nur um ein Testformular handelt, welches noch nicht mit einer Datenquelle verbunden ist.

Zweckmäßigerweise betätigen Sie die Schaltflächen in der folgenden Reihenfolge:

- `"=>"` (der Inhalt der vier Textboxen erscheint in der ListBox),
- `"Löschen",`
- `"<="`

Am Ende dieses Zyklus sollte die Eingabemaske wieder ihren anfänglichen Zustand aufweisen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_164_0.png)

## Bemerkungen

- Es würde überhaupt keine Rolle spielen, wenn Sie das Testprojekt statt in C# in VB geschrieben hätten, da man dem in der Assembly `FirmaLibrary.dll` enthaltenen Formular nicht ansieht, in welcher Programmiersprache es entstanden ist. Genau dies entspricht der .NET-Philosophie von der sprachübergreifenden komponentenbasierten Entwicklung!

- Beim Testen kann es zum häufigen Hin- und Her zwischen dem Projekt des Mutterformulars und dem erbenden Projekt kommen. Achten Sie dabei im ProjektExplorer immer auf das Vorhandensein des Verweises auf `FirmaLibrary` und ergänzen Sie ihn gegebenenfalls über das Kontextmenü `Verweis hinzufügen`...

## R54 Von vorhandenen Steuerelementen erben

In der .NET-Praxis kommt es häufig vor, dass Sie die Funktionalität in der Werkzeugkasten enthaltenen Steuerelemente erweitern wollen. Natürlich wird man dazu den leistungsfähigen .NET-Vererbungsmechanismus nutzen.

Die Visual Studio-Hilfe gibt dazu die folgende Anleitung:

- Ihr Projekt kann einen beliebigen Typ aufweisen, z.B. ein Windows Forms-Anwendung-Projekt oder ein Windows-Steuerelementbibliothek-Projekt (falls Sie eine Windows-Steuerelementbibliothek wählen, können Sie die folgenden zwei Schritte überspringen).

- Wählen Sie das Menü `Projekt(Geerbtes Steuerelement hinzufügen...`. Das Dialogfeld `Neues Element hinzufügen` wird angezeigt.

- Wählen Sie `Benutzerdefiniertes Steuerelement`, um ein neues benutzerdefiniertes Steuerelement dem Projekt hinzufügen.

Suchen Sie im Code-Editor nach der Zeile, in der die Basisklasse angegeben wird, von der geerbt werden soll (normalerweise Control) und ändern Sie den Namen der Basisklasse in den Namen des Steuerelements, von dem geerbt werden soll.

Das vorliegende Rezept zeigt einen etwas einfacheren Weg, bei dem das Gerüst einer leeren Klasse als Ausgangsbasis genutzt. Als "Versuchskaninchen" soll uns ein "handgestricktes" Steuerelement dienen, das von der Button-Klasse erbt.

Die bescheidenen Neuerungen unseres Button-Nachkömmlings:

- eine rote Umrandung,
- beim Niederdrücken soll der Button sich gelb verfärben.

## Quellcode der Klasse CNewButton

Öffnen Sie ein neues Projekt als normale Windows Forms-Anwendung. Über das Menü Projekt|Klasse hinzufügen... fügen Sie eine neue Klasse mit dem Namen CNewButton hinzu.

```
...
Binden Sie zusätzlich die folgenden beiden Namensräume ein:
using System.Windows.Forms;
using System.Drawing;
namespace WindowsFormsApplication1
{
Wichtig ist, dass Sie die neue Klasse CNewButton als Nachkommen der Button-Klasse deklarieren:
public class CNewButton : Button // erbt von Button-Klasse!
Eine Zustandsvariable für die Farbe des Buttons im Ruhezustand:
private Color bc;
Dem Konstruktor werden die Beschreibung(xt), die linke obere Ecke(x,y), die Höhe(h) und die Breite(b) des Buttons übergeben:
public CNewButton(string xt, int x, int y, int h, int b)
{
    this.Text = xt;
    this.Bounds = new Rectangle(new Point(x,y), new Size(b, h));
    bc = this.BackColor; // geerbte Standardfarbe "merken"
}
Die OnPaint-Ereignismethode wird überschrieben, um einen roten Rahmen auf das übergebene Graphics-Objekt zeichnen zu können:
protected override void OnPaint(PaintEventArgs e)
{
base.OnPaint(e); // Aufruf der Basisklassemethode
Graphics g = e.Graphics;
Pen p = new Pen(Color.Red, 3);
g.DrawRectangle(p, this.ClientRectangle); // rote Umrandung
}
```

HINWEIS: Vergessen Sie nicht den Aufruf von base.OnPaint zu Beginn, ansonsten erscheint statt des Buttons nur ein schwarzer Kasten!

Ebenfalls überschrieben werden müssen die Ereignisbehandlungen OnMouseDown/OnMouseUp, um das Ändern der Hintergrundfarbe zu ermöglichen:

```
protected override void OnMouseDown(MouseEventArgs e)
{
    base.OnMouseDown(e);
    this.BackColor = Color.Yellow;
}

protected override void OnMouseUp(MouseEventArgs e)
{
    base.OnMouseUp(e);
    this.BackColor = bc;
}
}
```

## Testoberfläche

Auf das Startformular (Form1) setzen wir einen ganz normalen Button mit der Beschriftung "Hinzufügen" (unsere neuen NewButton werden wir erst zur Laufzeit erzeugen).

## Quellcode Form1

```
public partial class Form1 : Form
{
```

Wir erzeugen und initialisieren unseren neuen Button mit einer einzigen Anweisung:

```
private CNewButton nb = new CNewButton("Bitte klicken!", 100, 50, 100, 300);
```

Da wir mit dem neuen Button etwas Nützlicheres anstellen wollen, sollte er zumindest auf das Click-Ereignis reagieren (natürlich hat er diese Fähigkeit von seiner Basisklasse geerbt). Im Konstruktorcode von Form1 verbinden wir das Click-Ereignis unseres neuen Buttons mit einem EventHandler:

```
public Form1()
{
    InitializeComponent();
nb.Click += new EventHandler(nb_Click);
}
```

Um den neuen Button sichtbar bzw. unsichtbar zu machen, muss er zur Controls-Auflistung von Form1 hinzugefügt bzw. von dieser entfernt werden.

```
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "Hinzufügen")
    {
        this.Controls.Add(nb);        // neuen Button hinzufügen
        button1.Text = "Entfernen";
    }
    else
    {
        this.Controls.Remove(nb);     // neuen Button entfernen
        button1.Text = "Hinzufügen";
    }
}
```

Den Eventhandler unseres neuen Buttons müssen wir komplett "per Hand" hinzufügen (Visual Studio unterstützt uns hierbei nicht!):

```
private void nb_Click(object sender, EventArgs e)
{
    MessageBox.Show("Der neue Button wurde geklickt!");
}
```

## Test

Nach Programmstart klicken Sie auf die Schaltfläche, um den riesigen neuen Button wie von Geisterhand hinzuzufügen bzw. ihn wieder verschwinden zu lassen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_167_0.png)
