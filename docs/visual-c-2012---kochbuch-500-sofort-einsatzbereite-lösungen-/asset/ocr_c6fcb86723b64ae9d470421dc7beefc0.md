Im folgenden `tabstop`-Parameter entspricht der Wert 8 genau einem Zeichen für die Tabstopbreite, beim Wert 32 erhält man dann die Standardbreite von 4 Zeichen. In unserem Fall verdoppeln wir die Standardbreite:

```
int[] tabstops = new int[] {64};
```

Der Aufruf:

```
SendMessage(textBox1.Handle, EM_SETTABSTOPS, tabstops.Length, tabstops);
```

Die folgende Anweisung zum Neuzeichen ist manchmal erforderlich, kann aber in unserem Fall auch weggelassen werden:

```
textBox1.Invalidate();
```

Ein Beispiel (die vergrößerten TabStops werden als Escape-Sequenzen eingefügt):

```
textBox1.Text = "Nachname" + "\t" + "Vorname" + "\t" + "Wohnort" + "\r\n\r\n"
    + "Müller" + "\t" + "Max" + "\t" + "Berlin" + "\r\n"
    + "Krause" + "\t" + "Alfred" + "\t" + "Hamburg" + "\r\n"
    + "Schneider" + "\t" + "Rosemarie" + "\t" + "Dresden" + "\r\n";
```

```
}
}
```

# Test

![](bbox=[0.117, 0.543, 0.655, 0.722])

# Bemerkung

+   - Die gezeigte Lösung kann nur für TextBox- und RichTextBox-Komponenten verwendet werden oder von eigenen Komponenten, die von den beiden erben.
+   - Wichtig: MultiLine muss true sein, sonst passiert nichts!