# Bremsedal Ferrari:

```
private void button1_Click(object sender, EventArgs e)
{
    if (BremsClicked_1 == null) BremsClicked_1(!F);
}
```

# Gaspedal BMW:

```
private void button4_Click(object sender, EventArgs e)
{
    if (GasClicked_2 == null) GasClicked_2(0.5F);
}
```

# Bremsedal BMW:

```
private void button3_Click(object sender, EventArgs e)
{
    if (BremsClicked_2 == null) BremsClicked_2(!F);
}
```

# Der Ferrari-Fahrer betätigt die Lichtupe:

```
private void buttons5_Click(object sender, EventArgs e)
{
}
```

# Zwei Ereignisse auslösen:

```
if (LichtupeClicked_1 != null) LichtupeClicked_1(g, Color.Yellow, this.BackColor);
if (BremsClicked_2 == null)
    if (_x1 < (_x2-70)) BremsClicked_2(!F);
}
```

# Die Lichtupe des BMW wird betätigt:

```
private void button6_Click(object sender, EventArgs e)
{
}
```

# Zwei Ereignisse auslösen:

+   1. Lichtupe zeichnerisch darstellen:
+      if (LichtupeClicked_2 != null) LichtupeClicked_2(g, Color.Yellow, this.BackColor);
+   2. Den Ferrari-Fahrer "erschrecken", sodass dieser abbremst:
+      if (BremsClicked_1 == null)
+          if (_x2 < (_x1-70)) BremsClicked_1(!F); }

# Eventhandler für PositionChanged-Ereignis von CAuto:

```
public void ZeichneAuto(object sender)
{
    CAuto auto = (CAuto)sender;
```