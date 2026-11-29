# Verwenden der Datenquelle

Nachdem Sie per Drag & Drop die Customers-Tabelle vom Datenquellen-Fenster auf Form1 gezogen haben, geschehen wundersame Dinge: Wie von Geisterhand entfaltet sich ein DataGrid-View-Datentigter, dessen Spalten bereits beschriftet sind, auf dem Formular. Am oberen Rand hat ein BindingNavigator Platz genommen. Im vollen Komponentenfach tummeln sich folgende Objekte:

+   - `northwindDataSet` eine Instanz des typisierten DataSets
+   - `customersTableAdapter` ein typisierter DataAdapter für die Customers-Tabelle
+   - `customersBindingSource` die Datenanbindung des Formulars
+   - `customersBindingNavigator` navigiert customersBindingSource

![](bbox=[0.12, 0.44, 0.87, 0.65])

**HINWEIS:** Die Komponenten `northwindDataSet` und `customersTableAdapter` lassen sich im komfortablen DataSet-Designer weiterbearbeiten (Aufruf über Kontextmenü).

# Test

Ohne dass Sie eine einzige Zeile Code geschrieben haben, liegt bereits eine voll funktionsfähige Anwendung vor, in der Sie nicht nur durch die Datensätze blättern können. Auch Editieren, Hinzufügen und (sofern die referenzielle Integrität nicht verletzt wird) Löschen sind möglich.