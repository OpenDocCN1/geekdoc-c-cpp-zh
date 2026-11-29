Die zweite Lösung ist mit häufigen Threadwechseln verbunden, wir sehen uns also die erste Lösung näher an.

# Lösung (bis .NET 4.0)

Wir lagern das Laden der Daten in eine Funktion aus, die eine komplette Liste zurückgibt:

```
```csharp
private ObservableCollection<BeispielKlasse> Datenabrufen_alteLoesung()
{
    ObservableCollection<BeispielKlasse> _threadKlasse =
        new ObservableCollection<BeispielKlasse>();
    for (int i = 0; i < 100; i++)
    {
        Thread.Sleep(100); // simuliert Laden aus der Quelle
        _threadKlasse.Add(new BeispielKlasse
        {
            Dummy = DateTime.Now.ToLongTimeString()
        });
    }
    return _threadKlasse;
}
```
```

Unser Aufruf:

```
```csharp
private void Button_Click_4(object sender, RoutedEventArgs e)
{
```
```

Anzeige, dass der Nutzer warten soll:

```
```csharp
this.Cursor = Cursors.Wait;
```
```

In einem extra Thread werden die Daten geladen:

```
```csharp
Task.Factory.StartNew<ObservableCollection<BeispielKlasse>>(
    Datenabrufen_alteLoesung).ContinueWith(t =>
```
```

Ist dies erfolgt, kopieren wir diese in die gebundene Liste:

```
```csharp
_BeispielCollection.Clear();
foreach (var s in t.Result)
{
    _BeispielCollection.Add(s);
}
```
```

Und blenden die Sanduhr aus:

```
```csharp
this.Cursor = null;
}, TaskScheduler.FromCurrentSynchronizationContext());
}
```
```

# Test

Nach dem Start wird die "Sanduhr" angezeigt, nach einigen Sekunden ist die Liste gefüllt. Wie Sie sehen, muss sich der Nutzer auch hier gedulden, die Oberfläche bleibt in dieser Zeit aber voll bedienbar.