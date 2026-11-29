HINWEIS: Doch Achtung: In diesem Fall werden auch die Formatierungen im XAML-Quelltext (Einrückungen!) berücksichtigt.

# BEISPIEL: Berücksichtigung von Leerzeichen und Zeilenumbrüchen

```
<Label xml:space="preserve">Hallo User,
hier steht jede Menge
Text mit Leerzeichen!
</Label>
```

Hallo User,
hier steht jede Menge
Text mit Leerzeichen!

Alternativ steht Ihnen auch die Variante mit der Kodierung als Sonderzeichen zur Verfügung:

```
<Label>Hallo User, hier kommen Leerzeichen: &#160;&#160;&#160;&#160;&#160;&#160;&#160;Text</Label>
```

Die Ausgabe:

Hallo User, hier kommen Leerzeichen: Text

# R111 Eigene Schriftarten in die Anwendung einbetten

WPF-Anwendungen sollen optisch was "hermachen" und so steht sicher auch die Frage, wie man eigene Schriftarten in der Anwendung nutzen kann.

Im Gegensatz zu den Windows Forms-Anwendungen ist es in WPF-Anwendungen recht trivial, eigene Schriftarten einzubetten und einzelnen Controls Styles zuzuweisen:

+   - Kopieren Sie die gewünschte Schriftart per Drag & Drop in Ihr WPF-Projekt.
+   - Weisen Sie einfach der FontFamily-Eigenschaft den Namen der Schriftart zu.

Doch Achtung, hier lauert ein hinterhältiger Fehler:

HINWEIS: Wie schon oben beschrieben, müssen Sie den Namen der Schriftart zuweisen, dies ist nicht der Dateiname!

# Oberfläche

Fügen Sie in Ihr WPF-Projekt einen Unterordner myFonts hinzu (das sorgt für etwas Ordnung im Projekt) und kopieren Sie in diesen die gewünschte Font-Datei: