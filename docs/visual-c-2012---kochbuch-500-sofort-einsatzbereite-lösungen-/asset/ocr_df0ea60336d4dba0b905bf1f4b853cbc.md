# Test

Nach dem Start klicken Sie ruhig mehrfach auf den Button zum Erzeugen neuer Einträge. Vom Erfolg können Sie sich entweder in der Ereignisanzeige oder aber auch mit der Beispielanwendung selbst (unterster Button) überzeugen:

![](bbox=[0.112, 0.215, 0.88, 0.595])

# Bemerkungen

+   - Bei einigen Überladungen des Konstruktors müssen Sie den Namen des Systems angeben. Verwenden Sie "", wenn es sich um den aktuellen PC handelt.

+   - Mit

```
dataGridView1.DataSource = new BindingSource(myEventLog, "Entries");
```

... können Sie sich die Einträge auch in einem DataGridView anzeigen lassen.

# R232 Das Windows-Systemprotokoll überwachen

Nachdem wir uns im Vorgänger-Rezept mit dem Hinzufügen neuer Einträge zum Systemprotokoll beschäftigt haben, wollen wir Ihnen jetzt eine Möglichkeit vorstellen, wie Sie mit Ihrer Anwendung auf Änderungen des Protokolls (auch durch andere Anwendungen) reagieren können.