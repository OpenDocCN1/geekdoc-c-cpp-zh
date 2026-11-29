```
private CAuto Auto1 = null;
private CAuto Auto2 = null;

public Form1()
{
    InitializeComponent();

    checkBox1.Enabled = true;
    checkBox2.Enabled = true;
}
```

Alle am Observer-Pattern beteiligten Objekte werden hier (und nur hier!) im Hauptformular erzeugt!

Eine Instanz des Subjekts (der "zu beobachtende" Teil des Observer-Patterns) erzeugen:

```
frm = new Form2();
```

Beide Observer erzeugen:

```
Auto1 = new CAuto("Ferrari", 0, 10, Color.Red);
Auto2 = new CAuto("BMW", 0, 110, Color.Blue);
```

Darstellen von Form2 als "falsches" MDI-Fenster:

```
frm.TopLevel = false;
frm.Parent = this;
```

Unsere Autorennbahn mit Steuerpult erscheint:

```
frm.Show();
}
```

Jetzt kommt das Wichtigste, d.h., wir definieren die ereignisgesteuerte Zusammenarbeit der drei beteiligten Objekte (frm, Auto1, Auto2).

Auto1 registrieren/deregistrieren:

```
private void checkBox1_CheckedChanged(object sender, EventArgs e)
{
    if (checkBox1.Checked)
```

Verknüpfung aller von Auto1 erzeugten und empfangenen Ereignisse mit ihren Handlern:

```
{
```

Das in Auto1 ausgelöste PositionChanged-Ereignis wird in Form2 verarbeitet:

```
Auto1.PositionChanged += frm.ZeichneAuto;
```

Übrigens ist obige Notation eine Vereinfachung, wie sie ab .NET 2.0 eingeführt wurde. Die ausführliche Schreibweise für die Instanzierung des Ereignisdelegaten wäre:

```
Auto1.PositionChanged += new Auto.PositionChangedHandler(frm.ZeichneAuto);
```

Obige ausführliche Schreibweise hat den Vorteil, dass man sofort den Typ des Ereignisdelegaten (PositionChangedHandler) und die Klasse, in welcher der Delegate-Typ deklariert wurde