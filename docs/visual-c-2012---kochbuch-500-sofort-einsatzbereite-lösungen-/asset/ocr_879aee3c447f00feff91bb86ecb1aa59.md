Anzeige der Zugnummer:

```
zugListe.Add0((nr + 1) / 2).ToString() + ""); // z.B. "1."
```

Anzeige des weißen Halbzugs, z.B. "Sb1–c3":

```
zugListe.Add1(zugText);
}
else
```

Anzeige des schwarzen Halbzugs:

```
zugListe.Add2(zugText);
}
```

Eine der verwendeten Hilfsfunktionen dient dazu, den Figurenty aus dem Index der ImageList zu ermitteln:

```
private string getFigur(int index)
{
    string figur = null;
    if (index < 6) return ""; // Bauer
    if ((index > 5) & (index < 10)) figur = "S"; // Springer
    if ((index > 9) & (index < 14)) figur = "L"; // Läufer
    if ((index > 13) & (index < 18)) figur = "T"; // Turm
    if ((index > 17) & (index < 22)) figur = "D"; // Dame
    if (index > 21) figur = "K"; // König
    return figur;
}
```

Eine andere Hilfsfunktion berechnet, ob ein Feld weiß (true) oder schwarz (false) ist (übergeben wird der Feldbezeichner in Schachnotation (z.B. "C2")):

```
private bool istWeiss(string Flame)
{
    char c = Convert.ToChar(Flame.Substring(0, 1)); // z.B. "C"
    int code = Convert.ToInt32(c); // Ascii-Code, z.B. 67
    int z = Convert.ToInt32(Flame.Substring(1, 1)); // z.B. 2
    int n = code + z; // 69
    return Convert.ToBoolean(n % 2);
}
...
```

# Test 2

Sie können jetzt die Figuren mit der Maus anfassen und, wie bei einem richtigen Schachbrett, auf beliebige Felder verschieben. Die Einhaltung der Schachregeln wird vom Programm (noch) nicht kontrolliert, Sie müssen sich also selbst darum kümmern, dass Sie regelkonforme Züge ausführen.