# Pegel in Diagramm eintragen:

```
g.DrawLine(new Pen(Color.Red, 0.1F), x, y0 - level * v, x, y0 + level * v);
```

# Abspeichern des Pegels im Puffer-Array:

```
BA[i] = level;
...
}
```

Damit muss nach einem Verdecken des Formulars das Diagramm nicht auf Nimmerwiedersehen verschwindet, muss es im Paint-Eventhandler der PaintBox komplett neu gezeichnet werden:

```
private void pictureBox1_Paint(object sender, PaintEventArgs e)
{
    Graphics g = e.Graphics;
    ...
}
```

Abstand zwischen zwei gespeicherten Werten auf Position i:

```
float dx = xmax / tmax * msec / 1;
```

Der Pufferspeicher wird bis zur Position i ausgelesen und angezeigt:

```
for (int j = 0; j < i; j++)
    g.DrawLine(new Pen(Color.Red, 0.1F), j*dx, y0 - BA[j] * v, j*dx, y0 + BA[j] * v);
}
```

# Test

Jetzt können Sie unmittelbar während der Sound-Aufnahme den kontinuierlichen Pegelverlauf "live" beobachten.

![](bbox=[0.112, 0.61, 0.88, 0.84])

Bei STOPP, bzw. nach Ablauf von 60 Sekunden, wird die Datei Test.wav automatisch im Projektverzeichnis abgelegt.