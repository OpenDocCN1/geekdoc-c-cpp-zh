Die gewünschten Skalenteilungen in Einheiten:
```
private const int xmax = 12, ymax = 10;
```

Den y-Maßstabsfaktor legen wir mit 10 fest, d.h., die Skalenteilung der y-Achse hat die Werte 0, 10, 20, ..., 100.
```
private const int my = 10;
```

Die Dehnungsfaktoren für die Darstellung der Achsen:
```
private const int fx = 40; // 40 Pixel / Einheit
private const int fy = 20; // 20 Pixel / Einheit
```

Die Anzahl Pixel pro Achse bestimmt die Auflösung des Diagramms:
```
private int xpix = xmax * fx;
private int ypix = ymax * fy;
```

Ein Array dient als Zwischenspeicher für die y-Werte:
```
private int[] a = new int[xmax];
```

Die Aktivitäten beim Laden des Formulars:
```
protected override void OnLoad(EventArgs e)
{
    string[] monate =
    ("Januar", "Februar", "März", "April", "Mai", "Juni",
    "Juli", "August", "September", "Oktober", "November", "Dezember");
    comboBox1.Items.AddRange(monate);
    comboBox1.SelectedIndex = 0; // Füllen der ComboBox
}
```

Damit das Diagramm zu Beginn nicht gar zu leer und trostlos aussieht, werden Zufallswerte eingetragen:
```
randomValues(); // Zufallswerte eintragen
base.OnLoad(e);
}
```

Die Hauptroutine drawBarGraph() hat es in sich, muss hier doch maßstabsgerecht das komplette Diagramm aufgebaut werden:
```
private void drawBarGraph()
{
```

Ohne ein Graphics-Objekt, dessen Koordinatenursprung wir auf die linke obere Ecke unseres Diagramms verschieben, geht gar nicht:
```
Graphics g = this.CreateGraphics();
g.TranslateTransform(x0, y0); // Koordinatenursprung verschieben
Pen p = new Pen(Color.Black, 1);
Brush b = new SolidBrush(Color.Black);
```