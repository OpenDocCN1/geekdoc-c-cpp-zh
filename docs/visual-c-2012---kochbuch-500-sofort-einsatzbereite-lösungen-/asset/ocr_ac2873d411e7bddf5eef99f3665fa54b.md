Die Rotation um den Punkt x0, y0 wird vorbereitet:

```
PointF rPunkt = new PointF(x0, y0); // Rotationspunkt
```

Die Matrix kapselt eine affine 3 x 3-Matrix, die die Umrechnungskoeffizienten für eine geometrische Transformation bereitstellt:

```
Matrix mtrx = new Matrix();
mtrx.RotateAt(alf, rPunkt, MatrixOrder.Append); // Rotation
```

Schließlich kann das Grafikobjekt transformiert werden:

```
g.Transform = mtrx;
```

Die Zeichenoperationen können wie in Normalposition kodiert werden:

```
g.DrawRectangle(myPen, new Rectangle(x0, y0 - mf > 10, mf + 10, mf + 10));
g.DrawRectangle(myPen, new Rectangle(x0 + mf > 1, y0 - mf > 8, mf > 3, mf > 4));
g.DrawRectangle(myPen, new Rectangle(x0 + mf > 6, y0 - mf > 8, mf > 3, mf > 8));
g.DrawLine(myPen, x0 - mf > 1, y0 - mf > 9, x0 + mf > 5, y0 - mf > 15);
g.DrawLine(myPen, x0 + mf > 5, y0 - mf > 15, x0 + mf > 11, y0 - mf > 9);
g.DrawEllipse(myPen, new Rectangle(x0 + mf > 4, y0 - mf > 13, mf > 2, mf > 2));
}
```

Die Bedienfunktionen entsprechen (fast) 100%-ig dem Vorgängerrezept.

Vergrößern:

```
private void button1_Click(object sender, EventArgs e)
{ mf++; }
```

Verkleinern:

```
private void button2_Click(object sender, EventArgs e)
{ mf--; }
```

Richtung ändern:

```
private void button3_Click(object sender, EventArgs e)
{ dirFlg = 1dirFlg; }
```

Im Tick-Event des Timers wird das Neuzzeichnen ausgelöst:

```
private void timer1_Tick(object sender, EventArgs e)
{
Graphics g = this.CreateGraphics();
g.Clear(this.BackColor); // Zeichnung löschen
if (dirFlg)
alf = alf + 2; // im Uhrzeigersinn drehen
else
alf = alf - 2;
drawHaus(); // neu zeichnen
}
```