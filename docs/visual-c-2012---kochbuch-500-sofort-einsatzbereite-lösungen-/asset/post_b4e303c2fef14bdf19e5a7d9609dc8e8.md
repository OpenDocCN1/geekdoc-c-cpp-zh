
Grafikobjekt für das Formular erzeugen und die Formularmitte feststellen:

```
g = this.CreateGraphics();
xm = this.Size.Width / 2;
```

Die Eigenschaften jedes einzelnen Auto-Objekts werden im Folgenden auf ihre Anfangswerte eingestellt.

Der rote Ferrari:

```
Auto1.x = xm - 110;    // an Startlinie ausrichten
Auto1.y = 10;          // obere Fahrbahn
Auto1.farbe = Color.Red;
```

Der blaue BMW:

```
Auto2.x = xm - 110;    // an Startlinie ausrichten
Auto2.y = 110;         // untere Fahrbahn
Auto2.farbe = Color.Blue;
}
```

Nun programmieren wir die Funktion der Gas- und Bremspedale.

Für den roten Ferrari:

```
private void button2_Click(object sender, EventArgs e)
{
    Auto1.Schneller(0.5F);
}

private void button1_Click(object sender, EventArgs e)
{
    Auto1.Bremsen(1F);
}
```

Für den blauen BMW:

```
private void button4_Click(object sender, EventArgs e)
{
    Auto2.Schneller(0.5F);
}

private void button3_Click(object sender, EventArgs e)
{
    Auto2.Bremsen(1F);
}
```

Auch um die optische Anzeige der Autos müssen wir uns kümmern (Übergabeparameter für die folgende Methode ist ein beliebiges Objekt vom Typ CAuto):

```
private void anzeigen(CAuto auto)    // Anzeigeroutine für ein Auto-Objekt
{
    auto.Zeichnen(g, this.BackColor);    // alte Position Übermalen
    auto.x += Convert.ToInt32(auto.va); // Verschieben der x-Position
    if (auto.x >= this.Width) auto.x = -xb; // Rand erreicht
    auto.Zeichnen(g, auto.farbe); // an neuer Position zeichnen
}
```

Für den periodischen Aufruf nach dem Prinzip "Flimmernkiste" ist der Timer zuständig:

```
private void timer1_Tick(object sender, EventArgs e)
{
    anzeigen(Auto1);
    anzeigen(Auto2);
}
}
```

### Test

Nach Programmstart stehen die zwei bunten Flitzer exakt ausgerichtet nebeneinander an der Mittelinie des Formulars. Stören Sie sich nicht am fehlenden Lenkrad, wagen Sie trotzdem ein kleines Rennen. Sie müssen dazu jedes Auto einzeln beschleunigen. Klicken Sie immer mehrmals hintereinander auf das "Gaspedal"¹. Ebenso verhält es sich mit dem "Bremspedal", was ähnlich wie bei einer "Stotterbremsung" zu bedienen ist:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_874_0.png)

### Bemerkungen

- Wenn Sie den Methoden `Schneller` und `Bremsen` unterschiedliche Parameter übergeben, werden die Autos auch unterschiedlich auf Gas bzw. Bremse reagieren.

- Warum wird der Methode `Anzeigen` auch noch die Farbe (`colr`) als Parameter übergeben anstatt direkt auf das Feld `Farbe` zuzugreifen? Der Grund hierfür ist rein technisch bedingt: Um das Auto an der alten Position zu löschen, muss es mit der Hintergrundfarbe des aufrufenden Formulars gezeichnet werden.

- Ein leichtes Flackern der Fahrzeuge ist aufgrund der verwendeten ungepufferten Vektorgrafiken normal. Eventuell ist durch Ändern der `Interval`-Eigenschaft des `Timers` eine bessere Darstellung zu erreichen¹.

## R272 Einen eigenen Konstruktor implementieren

Eine objektorientierte Sprache wie C# realisiert das Erzeugen von Objekten mit so genannten Konstruktoren. Bei einem Konstruktor handelt es sich um eine spezielle Methode innerhalb der Klassendeklaration, die für das Erzeugen (und Initialisieren) des Objekts verantwortlich ist².

"Was für einen Konstruktor haben wir beim Vorgängerbeispiel eingesetzt?", werden Sie nun zu Recht fragen. Hier die Antwort: "Es war der von `System.Object` geerbte Standard-Konstruktor!"

Grund unserer Unzufriedenheit ist, dass der Standardkonstruktor alle Eigenschaften auf Nullwerte bzw. Leerstrings initialisiert hat. Anschließend mussten die Werte mühsam über einzelne Befehle zugewiesen werden.

### BEISPIEL: Auszug aus dem Quelltext des Vorgängerrezepts

```
...
Auto1.x = xm - 110;
Auto1.y = 10;
Auto1.Farbe = Color.Red;
...
```

Lassen Sie es uns diesmal besser machen! Wir wollen unsere `CAuto`-Klasse mit einem "selbst gestrickten" Konstruktor nachrüsten!

### Erweiterung der Klassendefinition für CAuto

Wir öffnen die Datei `CAuto.cs` des Vorgängerrezepts und doktern ein wenig an der Klassendeklaration von `CAuto` herum, indem wir die folgende öffentliche Methode einfügen:

```
public CAuto(int xpos, int ypos, Color colr)
{
    x = xpos; y = ypos;    // Objekt initialisieren
    farbe = colr;          // ...
}
```

Dass es sich bei dieser Methode um einen Konstruktor handeln muss, erkennen Sie am Methodennamen CAuto, er entspricht dem Namen der Klasse.

### Vereinfachen des Codes von Form1

Wir öffnen nun das Codefenster von Form1 und fügen folgende Änderungen ein:

```
public partial class Form1 : Form

{

```

Beide Auto-Objekte werden jetzt nicht mehr deklariert und erzeugt, sondern nur noch deklariert:

```
private CAuto Auto1 = null;
private CAuto Auto2 = null;

public Form1()
{
    InitializeComponent();
    g = this.CreateGraphics();
    xm = this.Size.Width / 2;
```

Die Auto-Objekte werden mit dem neuen Konstruktor erzeugt und initialisiert:

```
Auto1 = new CAuto(xm - 110, 10, Color.Red);
Auto2 = new CAuto(xm - 110, 110, Color.Blue);

}
...
```

Dieser Quelltext ist doch jetzt gegenüber seinem Vorgänger etwas übersichtlicher geworden, oder?

### Test

Wenn Sie das Programm starten, werden Sie keinerlei funktionellen Unterschied zum Vorgängerbeispiel feststellen. Der Vorteil liegt lediglich in der Vereinfachung des Quellcodes.

## R273 Eigenschaften kapseln

Mit den Eigenschaften x, y, va und farbe unserer CAuto-Klasse haben wir im Vorgängerbeispiel bereits erfolgreich gearbeitet, wozu also dann noch Eulen nach Athen tragen?

Die Antwort: Mit dem Deklarieren von Eigenschaften als öffentliche Felder von CAuto haben wir das Brett an der dünnsten Stelle gebohrt, was nicht der sauberste und oft auch nicht der effektive Weg – warum?

Die "hohe Kunst" der OOP verbietet das direkte Herumdoktern an Variablen und verlangt, dass diese durch Methoden zu kapseln sind, um sich dadurch einen kontrollierten Lese-/Schreibzugriff zu unterwerfen. C# stellt dazu so genannte "Eigenschaftsmethoden" (Property-Procedures) zur Verfügung.

Ein Ziel dieses Rezepts ist beispielsweise das Ergänzen der Fahrzeug-Cockpits aus dem Vorgängerrezept um eine Tachometeranzeige. "Nichts einfacher als das!", werden Sie vielleicht denken, denn man kann ja auf die Eigenschaft _va_ (aktuelle Geschwindigkeit) auch direkt zugreifen. Doch gerade das macht die Sache so gefährlich – warum?

Jeder Fahrschulanfänger weiß, dass man bei einem realen Auto-Objekt die Eigenschaft "Geschwindigkeit" nicht direkt, sondern nur über die Methoden "Schneller" und "Bremsen" beeinflussen kann. Es gilt also, den Zugriff auf die Eigenschaft _va_ als Read-Only zu deklarieren, um damit ein Schreiben zu verhindern. Dies erreichen wir durch "Verstecken" von _va_, indem wir diese Variable nicht mehr als _public_, sondern als _private_-deklarieren und den öffentlichen Zugriff durch eine ReadOnly-Eigenschaft _Tacho_ kapseln. Auch den direkten Zugriff auf die Felder _x_, _y_ und _farbe_ werden wir durch entsprechende Eigenschaften unterbinden.

### Oberfläche

Beide Cockpits ergänzen wir durch Bezeichnungsfelder für die Tachoanzeige (_label1_ und _label2_):

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_877_0.png)

### Änderungen in der Klassendeklaration CAuto

```
public class CAuto
{
```

An die Stelle der öffentlichen Felder treten jetzt private Zustandsvariablen, denen wir aus Gründen der besseren Lesbarkeit des Quellcodes einen Unterstrich (_) voranstellen:

```
private int _x; // x-Position
private int _y; // y-Position
private float _va; // aktuelle Geschwindigkeit
private Color _frb; // Farbe
```

Ein Konstruktor sorgt für die Initialisierung der privaten Zustandsvariablen:

```
public CAuto(int xpos, int ypos, Color colr) : base()
{
    _x = xpos;
    _y = ypos;
    _frb = colr;
}
```

Die Eigenschaften kapseln mittels get- und set-Anweisungen den Zugriff auf die privaten Zustandsvariablen:

```
public int Xpos
{
    get { return _x; }
    set { _x = value; }
}
```

Die Eigenschaft Tacho erlaubt aus eingangs erwähnten Gründen nur den Lesezugriff. Dabei wollen wir zwecks besserer Ablesbarkeit die Anzeige um den Faktor 10 strecken:

```
public float Tacho
{
    get { return 10 * _va; }
}
```

Ebenfalls nur für den Lesezugriff wird die Eigenschaft Farbe benötigt:

```
public Color Farbe
{
    get { return _frb; }
}
...
```

### Änderungen in Form1

Auch in den folgenden Codeauszügen wird auf die entsprechenden Änderungen durch Fettdruck hingewiesen:

```
public partial class Form1 : Form
{
    ...
    private void anzeigen(CAuto auto)
    {
        auto.Zeichnen(g, this.BackColor);
        auto.Xpos += Convert.ToInt32(auto.Tacho);
        if (auto.Xpos > this.Width) auto.Xpos = -xb;
        auto.Zeichnen(g, auto.Farbe);
    }
    private void timer1_Tick(object sender, EventArgs e)
    {
        anzeigen(Auto1);
    }
}
