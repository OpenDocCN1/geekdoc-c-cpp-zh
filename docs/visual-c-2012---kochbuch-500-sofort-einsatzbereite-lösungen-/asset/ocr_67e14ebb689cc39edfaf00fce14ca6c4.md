```
anzeigen(Auto2);
label1.Text = (Auto1.Tacho.ToString() + " km/h";
label2.Text = (Auto2.Tacho.ToString() + " km/h";
}
```

Wenn Sie in Form1 an irgendeiner Stelle eine Anweisung wie z.B.

```
Auto1.Tacho = 85;
```

oder

```
Auto2.Farbe = Color.Green;
```

verwenden wollen, werden Sie beim Kompilieren durch Fehlermeldungen darauf hingewiesen, dass es sich bei Tacho und Farbe um ReadOnly-Eigenschaften handelt.

# Test

Rotes und blaues Auto haben jetzt eine Geschwindigkeitsanzeige. Ansonsten sind bei der Bedienung keinerlei Unterschiede zum Vorgängerrezept festzustellen.

![](bbox=[0.12, 0.46, 0.84, 0.82])