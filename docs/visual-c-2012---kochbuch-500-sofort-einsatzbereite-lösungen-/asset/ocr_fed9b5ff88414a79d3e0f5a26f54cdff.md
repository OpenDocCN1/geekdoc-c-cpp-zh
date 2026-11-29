Im Konstruktor wird die Ampel initialisiert, die privaten Variablen erhalten ihre Anfangswerte:

```
public cAmpel(Form f, float x, float y, int st, int t1, int t2, int t3, int t4)
{
    state = st;    // Anfangszustand
    frm = f;       // Form - Objekt
    xp = x; yp = y; // linke obere Ecke der Ampel
}
```

# Die vier Schaltphasen:

```
dt1 = t1 = 1000;   // Grün
dt2 = t2 = 1000;   // Gelb
dt3 = t3 = 1000;   // Rot
dt4 = t4 = 1000;   // Rot/Gelb
```

Die (private) Methode zum Zeichnen der Ampel. Übergabeparameter sind die Farben der drei Leuchten:

```
private void drawAmpel(Color f0, Color fM, Color fU)
{
    Graphics g = frm.CreateGraphics();
    g.FillRectangle(new SolidBrush(Color.Black), xp - 20, yp - 20, 90, 210); // Ampelkasten
    g.FillEllipse(new SolidBrush(f0), xp, yp, 50, 50);    // oben: Rot - Leuchte
    g.FillEllipse(new SolidBrush(fM), xp, yp + 60, 50, 50); // Mitte: Gelb - Leuchte
    g.FillEllipse(new SolidBrush(fU), xp, yp + 120, 50, 50); // unten: Grün - Leuchte
    g.Dispose();
}
```

Die einzige öffentliche Methode der Klasse ist deren Zustandsüberführungsfunktion. Als Parameter wird ein Timer-Objekt übergeben, dessen Interval-Eigenschaft der Dauer des neuen Zustands anzupassen ist:

```
public void nextState(Timer tm)
{
    switch (state)
    {
    case 1: drawAmpel(Color.Gray, Color.Gray, Color.LightGreen);
        tm.Interval = dt1; break;   // Grün
    case 2: drawAmpel(Color.Gray, Color.Yellow, Color.Gray);
        tm.Interval = dt2; break;   // Gelb
    case 3: drawAmpel(Color.Red, Color.Gray, Color.Gray);
        tm.Interval = dt3; break;   // Rot
    case 4: drawAmpel(Color.Red, Color.Yellow, Color.Gray);
        tm.Interval = dt4; break;   // Rot Gelb
    }
    state++;
    if (state == 5) state = 1;   // zurück zum Anfangszustand des Schaltzyklus
}
```