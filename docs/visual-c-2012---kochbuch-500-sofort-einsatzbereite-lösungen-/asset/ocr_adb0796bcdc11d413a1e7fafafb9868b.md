# # Test

Klicken Sie auf die Schaltflächen:

![](bbox=[0.12, 0.18, 0.76, 0.32])

# ## Bemerkung

Eine weitere geeignete Alternative mit der Möglichkeit, Controls einfach zu positionieren, bietet sich mit dem Table-Control an.

# ### BEISPIEL: Einfügen einer Schaltfläche in die erste Zeile, zweite Spalte

```
protected void Page_Load(object sender, EventArgs e)
{
    Button btn1 = new Button();
    btn1.Text = "Test";
    btn1.Width = 75;
    Table1.Rows[0].Cells[1].Controls.Add(btn1);
}
```

Das Ergebnis:

![](bbox=[0.12, 0.61, 0.76, 0.69])

HINWEIS: Die betreffende Zelle, bzw. die erforderlichen Zeilen und Spalten, müssen Sie vorher natürlich erstellen!

# ## R470 Doppelklicks auf Schaltflächen verhindern

Leidgeprüfte Programmierer werden ein Lied davon singen können. Es gibt immer ungeduldige Anwender, denen es nicht schnell genug geht. Also muss eben mehrfach auf die Schaltfläche geklickt werden. Dass dies den eigenen Programmen, bzw. deren Logik, nicht unbedingt förderlich ist, dürfte auf der Hand liegen.