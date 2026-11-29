![](bbox=[0.11, 0.11, 0.61, 0.38])

# # R284 Ein Tortendiagramm zeichnen

Da die GDI+-Funktionen Winkel als Parameter erwarten, ist das Erzeugen von Tortendiagrammen besonders einfach.

In diesem Rezept zeichnen wir mittels FillPie-Methode ein Tortendiagramm mit den Winkeln 100, 60 und 200 (in Grad).

# ## Oberfläche

Auch hier genügt ein leeres Formular!

# ## Quellcode

```
public partial class Form1 : Form
{
    ...
    protected override void OnPaint(PaintEventArgs e)
    {
        Graphics g = e.Graphics;
        Rectangle rec = new Rectangle(50, 20, 200, 200);
        g.FillPie(new SolidBrush(Color.Aqua), rec, 0, 100);
        g.FillPie(new SolidBrush(Color.Green), rec, 100, 60);
        g.FillPie(new SolidBrush(Color.Yellow), rec, 160, 200);
    }
}
```