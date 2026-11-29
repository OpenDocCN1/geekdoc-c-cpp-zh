Im Konstruktor übergeben Sie bereits den Meldungstext und die Überschrift des neuen Dialogs, der sich wie ein modales PopUp-Fenster verhält. Alternativ können Sie beide Werte auch über die Eigenschaften `Title` und `Content` setzen. Der Aufruf erfolgt mit `ShowAsync`, auch wenn die App-Oberfläche darunter sowieso nicht verneinbar ist.

```
```csharp
MessageDialog msgDlg = new MessageDialog("Hallo Welt!", "Wichtige Meldung");
var res = await msgDlg.ShowAsync();
} ...```
```

Der angezeigte Dialog:

![](bbox=[0.112, 0.3, 0.885, 0.5])

Meist bleibt es nicht bei einer einfachen Meldung, oft sollen auch verschiedene Optionen zur Auswahl stehen. Damit ergeben sich dann auch schon eine Reihe von Fragen:

+   - Wie erstelle ich weitere Schaltflächen?
+   - Wie weise ich das Standardverhalten bei Verwendung der ESC-/Enter-Taste zu?
+   - Wie werte ich die gewählte Taste aus?

Das folgende Beispiel soll diese Fragen beantworten.

```
```csharp
async private void Button_Click_3(object sender, RoutedEventArgs e)
{
```
```

Dialog erzeugen:

```
```csharp
MessageDialog msgDlg = new MessageDialog("Wählen Sie eine der Tasten",
"Die Qual der Wahl");```
```

Wir definieren eigene Tasten (Beschriftung, Handler, CommandId):

```
```csharp
msgDlg.Commands.Add(new UICommand("Taste 1", null, "t1"));
msgDlg.Commands.Add(new UICommand("Taste 2", null, "t2"));```
```

Taste 1 mit der Enter-Taste verbinden:

```
```csharp
msgDlg.DefaultCommandIndex = 0;```
```