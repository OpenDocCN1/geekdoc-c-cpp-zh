```
}
```

Der eigentliche Eventhandler:

```
void OnSuchvorschlägeFiltern(SearchPane sender,
    SearchPaneSuggestionsRequestedEventArgs args)
{
```

Per Parameter wird der bisher eingegebene Suchtext überreicht:

```
var suchtext = args.QueryText.ToLower();
```

Mittels Request können wir eine Liste von Suchvorschlägen an das Such-Panel zurückgeben. Dazu filtern wir unsere Suchliste nach den gewünschten Einträgen (per LINQ-Abfrage) und beschränken die Anzahl der Vorschläge auf fünf (mehr werden auch nicht angezeigt):

```
var request = args.Request;
if (!string.IsNullOrEmpty(suchtext))
{
    request.SearchSuggestionCollection.AppendQuerySuggestions(
        suchliste.Where(s => s.ToLower().StartsWith(suchtext)).Take(5));
}
}
```

Wie Sie die Stringliste an die SearchSuggestionCollection übergeben, hängt von den Gegebenheiten Ihres Programms ab. Beachten Sie jedoch, dass diese Aktion nicht zu lange dauert, Sie wissen ja: ... fast and fluid ...

> HINWEIS: Zum jetzigen Zeitpunkt wurde nur auf die Eingabe eines Wertes im Such-Panel reagiert und eine Liste von Vorschlägen im Panel angezeigt.

Kommen wir nun zu der Aktion, in der die eigentliche Suche "angestoßen" wird, d.h., der Nutzer bestätigt die Eingabe im Suchfeld oder er wählt einen Eintrag aus der Vorschlagsliste aus. In diesem Fall wird die Methode OnSearchActivated aufgerufen.

```
protected override void OnSearchActivated(
    Windows.ApplicationModel.Activation.SearchActivatedEventArgs args)
{
```

Beachten Sie, dass es zwei Gründe geben kann, warum diese Methode gestartet wird.

Variante1: Die App läuft bereits, und der Nutzer hat einen Suchtext eingegeben und bestätigt die Eingabe, oder er nutzt die Vorschlagsliste.

Variante 2: Die App wird direkt durch Auswahl der App im Such-Panel aktiviert, und wir haben es an dieser Stelle mit dem ersten Start der App zu tun. Auch hier müssen wir eine Liste von Vorschlägen bereitstellen.

Wir versuchen also zunächst eine bestehende Anzeigekonfiguration (Window → Frame) abzurufen, ist diese noch nicht vorhanden, erstellen wir einen neuen Frame (Erststart der App):

```
var previousContent = Window.Current.Content;
var frame = previousContent as Frame;
```