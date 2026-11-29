![](bbox=[0.123, 0.122, 0.779, 0.568])

# R137 ASP.NET- und WCF-Dienste einbinden

So schön das Konzept von Silverlight auch ist, früher oder später kommt die Frage auf, wie Sie zum Beispiel auf Datenbanken etc. zugreifen wollen. An dieser Stelle müssen Sie sich schnell von Konzepten wie DataSet, Connections etc. verabschieden, wird doch der Code immer auf dem Client ausgeführt und Ihre Datenbank(en) liegen auf einem anderen Server im Internet. An dieser Stelle bleibt Ihnen nichts anderes übrig, als die gewünschten Daten über eine Webdienst in Ihre Anwendung einzubinden.

Ausgangspunkt unseres Rezepts ist ein kleines Silverlight-Projekt mit dazugehörigem ASP.NET-Anwendungsprojekt.

Folgende Schritte müssen wir abarbeiten:

+   - Einfügen einer SQL Server-Datenbank
+   - Erstellen eines EDM-Datenmodells