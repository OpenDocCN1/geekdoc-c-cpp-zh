Das Ereignis auslösen, indem wir es einfach aufrufen:

SelectedColorChange(this, args);
    }
}

# Erzeugen des neuen Steuerelements

Kompilieren Sie das Projekt über das Menü Erstellen/ColorComboBox erstellen.

Wählen Sie das Menü Tools/Werkzeugkastenelemente auswählen ... und dort die Seite ".NET Framework-Komponenten". Klicken Sie auf die Durchsuchen-Schaltfläche und wählen Sie die eben erzeugte Assembly ColorComboBox.dll (im \bin\Debug-Unterverzeichnis des Projektordners).

Sie finden Ihr neues Steuerelement zunächst ganz oben im Werkzeugkasten:

![](bbox=[0.116, 0.386, 0.448, 0.602])

# Testprogramm

Öffnen Sie ein neues Projekt als normale Windows Forms-Anwendung und platzieren Sie die ColorComboBox auf dem Formular. Fügen Sie den folgenden Code für das SelectedColorChange-Ereignis hinzu:

```
private void colorComboBox1_SelectedColorChange(object sender,
    ColorComboBox.ColorChangeEventArgs e)
{
    this.BackColor = e.SelectedColor;
}
```

Jetzt können Sie sich von der Funktionsfähigkeit der neuen Komponente überzeugen und das Formular beliebig bunt einfärben: