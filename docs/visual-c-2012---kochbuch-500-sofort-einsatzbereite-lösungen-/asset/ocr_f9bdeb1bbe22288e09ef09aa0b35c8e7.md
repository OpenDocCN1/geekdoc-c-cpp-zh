Die BindingSource mit der List verbinden:

```
bindingSource1.DataSource = Persons;
```

Die Text-Eigenschaft der TextBoxen an die BindingSource an binden:

```
textBox1.DataBindings.Add("Text", bindingSource1, "Vorname");
textBox2.DataBindings.Add("Text", bindingSource1, "Nachname");
textBox3.DataBindings.Add("Text", bindingSource1, "Geburtstag");
checkBox1.DataBindings.Add("Checked", bindingSource1, "Student");
)
```

# Test

Sofort nach Programmstart können Sie durch die vorhandenen Datensätze blättern:

![](bbox=[0.112, 0.385, 0.505, 0.562])

Auch das Editieren und Löschen von Datensätzen ist möglich, allerdings ist keine Datenpersistenz implementiert, d.h., alle vorgenommenen Änderungen sind nach Beenden des Programms futsch. Eine Lösung zeigt

+   ▶ R359 Eine sequenzielle Datei lesen und schreiben

# R87 Anwendungseinstellungen an Controls binden

Mit der Eigenschaft ApplicationSettings lassen sich Steuerelemente bereits zur Entwurfszeit an die von Ihnen in die Konfigurationsdatei (App.config) eingetragenen anwendungs- oder benutzerspezifischen Eigenschaften binden. Außerdem ergeben sich bequeme Möglichkeiten für nachträgliche Anpassungen des Programms an die Bedürfnisse des Benutzers.

# App.config

Ob Ihr Projekt bereits über eine App.config verfügt, sehen Sie im Projektmappen-Explorer: