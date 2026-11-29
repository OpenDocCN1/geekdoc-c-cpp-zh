Die Ereignisbehandlung für den Button:

```
private void _button1_Click()
{
    string s = null;
}
```

Eine einfache Meldung anzeigen (nur zur Kontrolle):

```
MessageBox.Show("Button1_Click");
```

Wir instanziieren ein WinForm und füllen es mit Daten aus einem Access-Formular:

```
Form1 f = new Form1();
f.textBox1.Text = _combol.RowSource.Replace("'", "\r\n");
```

Anzeige des Dialogs:

```
f.ShowDialog();
```

Auswerten und Anpassen der ComboBox in Access:

```
_combol.RowSource = "";
s = f.textBox1.Text.Replace("\r\n", "");
_combol.RowSource = s;
}
```

Hier könnten wir auf das Schließen des Access-Formulars reagieren:

```
private void _form1Close()
{
    MessageBox.Show("Und jetzt ist das Formular zu ....");
}
```

```
...
]
```

HINWEIS: Wir hätten obige Aufgabenstellung sicher auch mit Webservices oder Remoting bzw. den Zugriff auf den SQL Server bereichern können, aber das Beispiel wird dadurch sicher nicht übersichtlicher.

# Oberfläche Add-In

Wie Sie dem obigen Listing entnehmen konnten, rufen wir auch ein .NET-Formular auf. Dieses müssen wir zunächst erstellen (Menü Projekt|Windows Form hinzufügen). Fügen Sie eine TextBox und einen Button ein und legen Sie die Multiline-Eigenschaft der TextBox mit True fest.

HINWEIS: Vergessen Sie nicht die Modifiers-Eigenschaften auf Public festzulegen!

Damit wir das Formular auch deutlich von einem Access-Formular unterscheiden können, setzen wir die Opacity-Eigenschaft (Transparenz) auf 50%.