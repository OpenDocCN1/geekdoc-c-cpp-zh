```
private void Form_FormClosing(object sender, FormClosingEventArgs e)
{
    e.Cancel = Shutdown; }
}
```

HINWEIS: Bevor jetzt lautstarke Proteste etc. einsetzen: Sie können auch einfach den folgenden Code verwenden, um das Herunterfahren zu verhindern.

# BEISPIEL: Verhindern eines System-Shutdown ohne Botschaftsauswertung

```
private void Form_FormClosing(object sender, FormClosingEventArgs e)
{
    e.Cancel = (e.CloseReason == CloseReason.WindowsShutdown);
}
```

# Test

Starten Sie die Anwendung ohne Visual Studio und versuchen Sie das System herunterzufahren.

# R219 Alle geöffneten Windows Fenster ermitteln

Das vorliegende Rezept ermöglicht Ihnen den Einblick in einige Windows-Interna. Gleichzeitig werden Sie mit den Möglichkeiten von Callback-Prozeduren vertraut gemacht.

Ziel unseres Programms ist die Darstellung aller Fenster, die sich auf dem Windows-Desktop befinden. Sie werden feststellen, dass es einige Fenster mehr sind, als Sie auf den ersten Blick vermutet haben.

Zwei Varianten bieten sich an:

+   - Verwenden der Process-Klasse und Ermittlung aller Hauptfenster
+   - Verwenden der API-Funktion EnumWindows

HINWEIS: Mit der zweiten Variante finden Sie alle Windows-Fenster.

# Oberfläche

Ein Windows Form und zwei ListBoxen.

# Quelltext (Verwendung Process-Klasse)

```
using System.Diagnostics;
...
private void Form_Load(object sender, EventArgs e)
{
```