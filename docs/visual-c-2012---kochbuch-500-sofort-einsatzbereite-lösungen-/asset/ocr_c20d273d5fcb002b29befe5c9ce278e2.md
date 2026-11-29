```
public override void Zeichnen(Graphics g, Color colr)
{
    Brush b = new SolidBrush(colr);
    Pen p = new Pen(colr);
    g.FillRectangle(b, x + 10, y + 5, 30, 20); // linkes Hinterrad
    g.FillRectangle(b, x + 10, y + 66, 30, 20); // rechtes Hinterrad
    g.FillRectangle(b, x + 80, y + 10, 30, 15); // rechtes Vorderrad
    g.DrawLine(p, x + 25, y + 80, x + 66, y + 30); // rechtes Vorderrad
    g.DrawLine(p, x + 25, y + 60, x + 25, y + 50); // linke Hinterachse
    g.DrawLine(p, x + 25, y + 60, x + 25, y + 30); // linke Hinterachse
    g.DrawLine(p, x + 95, y + 20, x + 95, y + 35); // rechtes Hinterachse
    g.DrawLine(p, x + 95, y + 55, x + 95, y + 65); // rechtes Vorderachse
    g.DrawLine(p, x + 95, y + 55, x + 70, y + 50); // linke Vorderachse
    g.DrawLine(p, x + 30, y + 30, x + 70, y + 30); // linke Karosserieseite
    g.DrawLine(p, x + 70, y + 30, x + 110, y + 40);
    g.DrawLine(p, x + 110, y + 40, x + 110, y + 50); // vordere Stoßstange
    g.DrawLine(p, x + 70, y + 60, x + 110, y + 60); // rechtes Karosserieseite
    g.DrawLine(p, x + 70, y + 60, x + 110, y + 50);
    g.DrawLine(p, x + 30, y + 60, x + 30, y + 30); // hintere Stoßstange
    g.FillEllipse(b, x + 45, y + 35, 20, 20); // Cockpit
}
```

# Klassendefinition CFahrrad

Auf zu CAuto völlig analoge Weise wird eine eigene Klasse CFahrrad als Nachkomme von CFahrzeug definiert:

```
public class CFahrrad : CFahrzeug
{
    public CFahrrad(int x, int y, Color c): base(x, y)
    {
        _frb = c;
    }

    public override void Schneller(float dv)
    {
        base.Schneller(dv);
        if (_va > 50) _va = 50;
    }

    public override void Zeichnen(Graphics g, Color colr)
    {
        Brush b = new SolidBrush(colr);
        Pen p = new Pen(colr);
        g.DrawLine(p, x, y + 20, x + 20, y + 20); // Hinterrad
        g.FillRectangle(b, x + 20, y + 11, 20, 18); // Oberkörper
        g.FillEllipse(b, x + 36, y + 16, 8, 8); // Kopf mit Helm
        g.DrawLine(p, x + 40, y + 11, x + 50, y + 11); // linker Arm
        g.DrawLine(p, x + 40, y + 28, x + 50, y + 28); // rechter Arm
    }
}
```