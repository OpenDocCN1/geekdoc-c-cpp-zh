```
using System.Drawing; // für die Grafikoperationen
```

Zunächst sind einige globale Variablen hinzuzufügen:

```
private Graphics g = null; // Graphics-Objekt für PaintBox
private byte[] BA = null; // Puffer-Array für die Pegelwerte
private float ymax, // Breite des Diagramms (Pixel)
    y0, // y-Koordinate der Diagramm-Mittellinie (Pixel)
    v; // Streckungsfaktor der Amplitude
private int i = 0; // Zähler für Timer-Ticks ab Start
private DateTime tStart; // Startzeit der Aufnahme
private int msec = 0; // seit Start abgelaufene Zeit in Millisekunden
```

Die Pegelabfrage soll alle 10 ms stattfinden, die Länge des aufzuzeichnenden Diagramms beträgt 1 Minute:

```
private const int iv = 10; // Timer-Intervall (ms)
private const int tmax = 60000; // Länge der Zeitachse (ms)
```

# Initialisieren der globalen Variablen:

```
private void Form1_Load(object sender, EventArgs e)
{
    ...
    g = pictureBox1.CreateGraphics();
    iv = Timer1.Interval; // Voreinstellung 10ms
```

Die erforderliche Größe des Puffer-Arrays ergibt sich aus obigen Konstanten:

```
BA = new Byte[tmax * iv]; // 6000 gespeicherte Werte (ca. 60sek)
```

# Abmessungen des Diagramms:

```
xmax = pictureBox1.Width;
y0 = pictureBox1.Height / 2;
```

Der vom MCI gelieferte Maximalpegel beträgt 127. Da bei Vollaussteuerung der obere bzw. untere Rand der PaintBox nicht ganz erreicht werden soll, bauen wir in den Streckungsfaktor eine kleine Reserve ein:

```
v = y0 / 140;
...
}
```

# Eine Ergänzung im Click-Eventhandler des Buttons:

```
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "START")
    {
        ...
```