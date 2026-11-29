Ein Konstruktor sorgt für die Initialisierung der privaten Zustandsvariablen:

```
public Auto(int xpos, int ypos, Color colr) : base()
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
}
```

# Änderungen in Form1

Auch in den folgenden Codeauszügen wird auf die entsprechenden Änderungen durch Fettdruck hingewiesen:

```
public partial class Form1 : Form
{
    ...
    private void anzeigen(Auto auto)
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
```