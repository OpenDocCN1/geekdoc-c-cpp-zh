Taste 2 mit der Escape-Taste verbinden:
```csharp
msgdlg.CancelCommandIndex = 1;
```
Dialoganzeige:
```csharp
var res = await msgdlg.ShowAsync();
```
Auswertung per CommandID:
```csharp
ListBox1.Items.Insert(0, "Gewählt: " + res.Id);
```
...
Nach dem Klick auf eine der Tasten wird entweder "1" oder "2" zurückgegeben.

![](bbox=[0.153, 0.343, 0.846, 0.502])

Nicht jeder wird mit der im vorhergehenden Beispiel gezeigten Lösung glücklich, wer mag, kann die Auswertung der Tasten auch per Lambda-Ausdruck oder per Methode vornehmen. Zwei Beispiele zeigen, wie es geht:

```
```csharp
async private void Button_Click_4(object sender, RoutedEventArgs e)
{
    MessageDialog msgdlg = new MessageDialog("Wählen Sie eine der Tasten",
        "Die Qual der Wahl");
```
```

Mit Hilfe des Command-Parameters können Sie im Lambda-Ausdruck die Beschriftung und optional die CommandID bestimmen:

```
```csharp
msgdlg.Commands.Add(new UICommand("Taste 1", (c) =>
{
    ListBox1.Items.Insert(0, "Taste [" + c.Label + "] wurde gedrückt!");
}));
msgdlg.Commands.Add(new UICommand("Taste 2", (c) =>
{
    ListBox1.Items.Insert(0, "Taste [" + c.Label + "] wurde gedrückt!");
}));
msgdlg.DefaultCommandIndex = 0;
msgdlg.CancelCommandIndex = 1;
var res = await msgdlg.ShowAsync();
ListBox1.Items.Insert(0, "Gewählt: " + res.Id);
```
```