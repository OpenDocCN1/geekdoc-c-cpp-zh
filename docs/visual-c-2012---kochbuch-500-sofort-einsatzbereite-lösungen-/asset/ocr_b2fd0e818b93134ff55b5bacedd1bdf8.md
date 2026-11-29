# Ausgabe von zufälligen Linien über den gesamten Blattbereich:

```
g.DrawString("Zufallslinien ohne Clipping", new Font("Arial", 10,
    FontStyle.Bold, GraphicsUnit.Millimeter), Brushes.White, 70, 50);

g.PageUnit = GraphicsUnit.Display;
for (int i = 0; i < 500; ++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
case 9:
```

HINWEIS: Vergleichen Sie den Ausdruck mit der Druckvorschau, werden Sie feststellen, dass die Druckvorschau die physikalischen Seitenränder nicht berücksichtigt.

# Berücksichtigung der Seitenränder bei der Druckausgabe:

```
g.DrawString("Zufallslinien mit Clipping", new Font("Arial", 10,
    FontStyle.Bold, GraphicsUnit.Millimeter), Brushes.White, 70, 50);
g.PageUnit = GraphicsUnit.Display;
g.SetClip(e.MarginBounds);
for (int i = 0; i < 500; ++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
case 10:
```

# Berücksichtigung der Seitenränder sowie Verschieben des Offsets bei der Druckausgabe:

```
g.PageUnit = GraphicsUnit.Display;
g.SetClip(e.MarginBounds);
g.TranslateTransform(e.MarginBounds.Left, e.MarginBounds.Top);
for (int i = 0; i < 500; ++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
}
```

# Seitennummer einblenden:

```
g.DrawString("Seite: " + printpage, new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Red, 10, 10);
```

# Vorbereiten der nächsten Seite:

```
page++;
```

# Berücksichtigung des Druckbereichs:

```
switch (e.PageSettings.PrinterSettings.PrintRange)
{
    case PrintRange.SomePages:
```