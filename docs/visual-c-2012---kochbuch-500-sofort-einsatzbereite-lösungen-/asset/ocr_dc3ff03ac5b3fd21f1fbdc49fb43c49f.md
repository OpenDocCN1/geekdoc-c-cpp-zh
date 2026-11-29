```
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

# Testoberfläche

Auf das Startformular (Form1) setzen wir einen ganz normalen Button mit der Beschriftung "Hinzufügen" (unsere neuen NewButton werden wir erst zur Laufzeit erzeugen).

# Quellcode Form1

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
```