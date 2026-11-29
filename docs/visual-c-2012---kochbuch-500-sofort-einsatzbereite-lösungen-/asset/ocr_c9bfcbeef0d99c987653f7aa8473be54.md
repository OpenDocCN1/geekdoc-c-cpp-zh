# # R121 Den Pfad der aktuellen Anwendung bestimmen

Windows Forms-Programmierer werden sicher vergeblich nach den entsprechenden Eigenschaften des Application-Objektes Ausschau gehalten haben – es gibt sie einfach nicht.

Statt vieler Worte an dieser Stelle gleich die Lösung in Form einiger Beispiele.

# ### BEISPIEL: Den Pfad der aktuellen Anwendung

```
AppDomain.CurrentDomain.BaseDirectory
```

# ### BEISPIEL: Möchten Sie den Pfad und Namen der aktuellen Anwendung bestimmen, verwenden Sie die folgende Eigenschaft:

```
System.Reflection.Assembly.GetExecutingAssembly().Location
```

# ### BEISPIEL: Das Datenverzeichnis bei XBAP-Anwendungen bestimmen Sie mit:

```
ApplicationDeployment.CurrentDeployment.DataDirectory
```

# # R122 Formulare per Reflection auswählen und anzeigen

Ihr Projekt enthält jede Menge Formulare und Sie wollen sie nicht alle "fest verdrahten", sondern sie dem Nutzer per ListBox zur Auswahl anzeigen.

Nichts leichter als das, mit dem Reflection-Mechanismus ist die Anzeige der vorhandenen Formulare (die vorhandenen Klassen) kein Problem, auch der Aufruf einer Formularinstanz ist auf diesem Weg möglich.

# ## Oberfläche

Erstellen Sie zunächst ein neues WPF-Projekt und fügen Sie einige Formulare hinzu. Für die Auswahl nutzen Sie das Formular Auswahl.xaml:

```
<Window x:Class="Datenbindung.Auswahl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Wählen Sie ein Beispiel:" Height="300" Width="300" Loaded="Window_Loaded">
    <Grid>
        <ListBox Name="ListBox1" SelectionChanged="ListBox1_SelectionChanged" />
    </Grid>
</Window>
```

Damit dieses Auswahlformular auch angezeigt wird, ändern Sie die Datei App.xaml wie folgt:

```
<Application x:Class="Formularauswahl1.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
```