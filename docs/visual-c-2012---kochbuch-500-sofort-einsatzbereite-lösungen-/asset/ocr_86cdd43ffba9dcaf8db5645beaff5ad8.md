Folgende Schritte werden wir abarbeiten:

+   - Einfügen einer SQL Server-Datenbank
+   - Erstellen eines Entity Data Models
+   - Erstellen des WCF Data Service
+   - Einbinden des WCF Data Service in das Silverlight-Projekt
+   - Konfigurieren der Silverlight-Oberfläche und Abrufen der Daten

# Einrichten der SQL Server-Datenbank

Wir starten mit dem Erstellen der Datenbank, dazu nutzen wir die Beispieldatenbank Northwind.mdf.

Erstellen Sie zunächst einen neuen App_Data-Ordner im ASP.NET-Web-Projekt (nicht im Silverlight-Projekt), indem Sie im Projektmappen Explorer mittels Kontextmenü den Eintrag Hinzufügen|Hinzufügen ASP.NET Ordner|App_Data aufrufen. In den neu erstellten Ordner ziehen Sie einfach die Datei Northwind.mdf per Drag & Drop hinein:

![](bbox=[0.11, 0.455, 0.52, 0.665])

Damit ist der "Datenbank-Import" abgeschlossen und wir können uns um das Datenmodell kümmern.

# Erstellen des Entity Data Models

Im Gegensatz zum vorhergehenden Rezept benötigen wir jetzt in jedem Fall ein ADO.NET Entity DataModel, da nur dieses per WCF Data Service freigegeben werden kann. Erstellen Sie also mittels Projektmappen Explorer (Kontextmenü Hinzufügen|Neues Element hinzufügen) ein ADO.NET Entity DataModel.

Wählen Sie im folgenden Assistenten als Datenquelle unsere Northwind-Datenbank aus und fügen Sie die beiden Tabellen Customers und Products in das Datenmodell ein: