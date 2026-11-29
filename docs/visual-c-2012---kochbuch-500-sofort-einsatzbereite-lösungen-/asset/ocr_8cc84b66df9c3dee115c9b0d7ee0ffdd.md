Nicht vergessen: Jedes erzeugte Steuerelement muss zur Controls-Auflistung des Formulars hinzugefügt werden:

```
this.Controls.Add(lb);
}
}
```

Der Click-Eventhandler zeigt den Wert der Tag-Eigenschaft an:

```
private void lb_Click(object sender, EventArgs e)
{
    Label lb = sender as Label;
    label1.Text = lb.Tag.ToString();
}
```

Wegen der für die Beschriftung erforderlichen Grafikoperationen erfolgt der Aufruf in der überschriebenen OnPaint-Methode der Form-Basisklasse:

```
protected override void OnPaint(PaintEventArgs e)
{
    createChessTable(60, 20, 30);
    base.OnPaint(e);    // Basisklassenmethode aufrufen
}
```

# Test

Gleich nach dem Start überrascht Sie ein säuberlich beschriftetes Schachbrett. Klicken Sie auf ein Feld, so wird der den Schachregeln entsprechende Feldbezeichner angezeigt.

![](bbox=[0.116, 0.613, 0.525, 0.923])