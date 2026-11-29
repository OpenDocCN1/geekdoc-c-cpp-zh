```
}
    return Convert.ToDouble(aMethod.Invoke(obj, new Object[] { x }));
    }
}
```

# Quellcode Form1

```
public partial class Form1 : Form
{
    ....
```

Wir überschreiben die OnPaint-Methode des Formulars, dadurch wird auch nach vorübergehendem Verdecken des Fensters das Diagramm immer wieder neu erstellt:

```
protected override void OnPaint(PaintEventArgs e)
{

```

Um den Quellcode überschaubar zu halten und nicht vom Wesentlichen abzulenken, haben wir hier die Anfängeeinstellungen für das Diagramm der Funktion y = sin(x)/x optimiert:

```
Single x = -40;
Single y = 0;
Single xold = x;
Single yold = y;
Single scaleX = this.Width/(2*x);
Single scaleY = -(this.Height-20) / 2;
Single incr = 80f / this.Width;
Pen p = new Pen(Color.Black, 2);
```

Nicht zu vergessen ist das Zuweisen eines Graphics-Objekts, auf welches das Diagramm gezeichnet werden kann:

```
Graphics g = e.Graphics;
```

Koordinatensystem verschieben:

```
g.TranslateTransform(this.Width / 2, this.Height / 2);
```

Koordinatenachsen zeichnen:

```
g.DrawLine(Pens.Red, -this.Width, 0, this.Width, 0);
g.DrawLine(Pens.Red, 0, -this.Height, 0, this.Height);
```

Anzeige optimieren:

```
g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
```

Funktion berechnen und ausgeben:

```
for (int i = 0; i < this.Width; i++)
{
    if (x == 0) x = 0.00001f;
    y = Convert.ToSingle(Calculator.X.Calc(textBox1.Text, x));
x += incr;
}
```