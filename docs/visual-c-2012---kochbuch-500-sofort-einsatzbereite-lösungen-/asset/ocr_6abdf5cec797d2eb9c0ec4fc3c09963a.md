# Quellcode

```
public partial class Form1 : Form
{
 ...
}
```

Die folgende Methode erzeugt ein "Schachbrett". Übergabeparameter sind x0, y0 (linke obere Ecke des Bretts) und a (Breite und Höhe eines einzelnen Felds).

```
public void createChessTable(int x0, int y0, int a)
{

```

Die folgenden drei Anweisungen sind für die Beschriftung der Zeilen und Spalten erforderlich:

```
Graphics g = CreateGraphics();
g.TranslateTransform(x0, y0);
Brush b = new SolidBrush(Color.Black);
```

Das Schachbrett wird als zweidimensionale Matrix aus 64 Label-Controls generiert:

```
Label lb = null;
Color farbe = Color.White;
```

Alle Zeilen durchlaufen:

```
for (int z = 0; z < 8; z++)
{
 if (farbe.Equals(Color.Black)) farbe = Color.White;
 else farbe = Color.Black;
}
```

Beschriftung der Zeilen:

```
g.DrawString((8 - z).ToString(), new Font("Arial", 8), b, -30, a + z + 10);
```

Alle Spalten durchlaufen:

```
for (int s = 0; s < 8; s++)
{
 lb = new Label();
 lb.Bounds = new Rectangle(x0 + s * a, y0 + z * a, a, a);
 if (farbe.Equals(Color.Black)) farbe = Color.White;
 else farbe = Color.Black;
 lb.BackColor = farbe;
}
```

Der Bezeichner eines Feldes wird in der Tag-Eigenschaft hinterlegt:

```
lb.Tag = (char)(s + 65) + (8 - z).ToString();
```

Beschriftung der Spalten:

```
g.DrawString((char)(s + 65).ToString(), new Font("Arial", 8),
 b, s + a + 10, y0 + 8 * a);
```

Einen gemeinsamen Click-Eventhandler anmelden:

```
lb.Click += lb_Click;
```