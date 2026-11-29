```
g.DrawLine(p, x * scalex, y * scaley, xold * scalex, yold * scaley);
    xold = x;
    yold = y;
    }
    base.OnPaint(e);
}
```

Der folgende Eventhandler sorgt für die Umwandlung eines Dezimalkommas in einen Dezimalpunkt und für das Neuziehen des Formulars nach Betätigen der Enter-Taste:

```
private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
{
    if (e.KeyChar == ',') e.KeyChar = '.';
    else if (e.KeyChar == (Char)Keys.Enter)
    {
        this.Refresh();
        e.Handled = true;
    }
}
```

# Test

Gleich nach Programmstart erscheint das Diagramm der Funktion sin(x)/x. Die Grafik wird auch nach vorübergehendem Verdecken des Fensters in Windeseile wieder aufgebaut, da nur einmal kompiliert werden muss.

![](bbox=[0.12, 0.56, 0.73, 0.86])