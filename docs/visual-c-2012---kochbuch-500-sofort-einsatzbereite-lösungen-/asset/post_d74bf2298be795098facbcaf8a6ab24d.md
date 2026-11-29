
dataGridViewTextBoxColumn2.Width = 80;
// dataGridViewTextBoxColumn3:
dataGridViewTextBoxColumn3.DataPropertyName = "Bemerkung";
dataGridViewTextBoxColumn3.HeaderText = "Bemerkungen";
dataGridViewTextBoxColumn3.Name = "Bemerkungen";
dataGridViewTextBoxColumn3.Width = 170;
}

## Test

Nach der Eingabe einer gültigen KundenNr und der Auswahl eines sinnvollen Anfangs- und Endedatums sehen Sie nach kurzer Wartezeit die vom Webdienst gelieferten Datensätze. Sie können nun hemmungslos an den Datensätzen herumdoktern und versuchen, die Änderungen in der Datenbank zu speichern.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1380_0.png)

## Bemerkungen

- Falls Sie mehr als drei Spalten anzeigen wollen, müssen weitere DataGridViewTextBoxColumn-Objekte erzeugt und zur dataGridView1.Columns-Collection hinzugefügt werden.
- Erweitern Sie den Webdienst um weitere Methoden, z.B. getKunden, um im Client die Namen aller Kunden in einer ListBox anzeigen und auswählen zu können.
- Reduzieren Sie die zu übertragende Datenmenge, indem Sie in das SELECT-Statement der SQL-Abfrage nur die gewünschten Spalten einfügen.

## Web-Client (Web Forms)

Dass sich ein Client für den Webservice problemlos als Windows Forms-Anwendung realisieren lässt, haben Sie im vorhergehenden Abschnitt gesehen. Zum Vergleich werden wir dieselbe Aufgabenstellung nochmals mit einem Web-Client, d.h. einer Web Forms-Anwendung, umsetzen.

Der Vorteil für den Anwender, er muss nicht erst das .NET-Framework installieren, ein halbwegs moderner Browser genügt für die Anzeige der Webapplikation.

## Änderung am Webservice

Ein wesentlicher Unterschied zwischen Web- und Windows-Anwendungen erfordert allerdings eine kleine Änderung unseres Webdienstes. Da wir das DataSet nicht sinnvoll in der Webanwendung zwischenspeichern können (auf eine Session-Variable verzichten wir an dieser Stelle besser), werden wir lediglich eine Zeile des jeweiligen DataSets aktualisieren. Dazu fügen wir die neue Webservice-Methode setBestellung in den Webservice ein:

```
[WebMethod]
public void setBestellung(Int32 Kundnr, string Bemerkung)
{
    OleDbConnection conn = new OleDbConnection(connStr);
```

Mit Hilfe der Kundennummer kann jetzt der Bemerkungstext geändert werden:

```
OleDbCommand cmd = new OleDbCommand("UPDATE Bestellung SET Bemerkung = " +
"' ? WHERE Kundnr = '?", conn);
cmd.Parameters.AddWithValue("Bemerkung", Bemerkung);
cmd.Parameters.AddWithValue("Kundnr", Kundnr);
conn.Open();
cmd.ExecuteNonQuery();
conn.Close();
}
```

HINWEIS: Starten Sie den Webservice nach den Änderungen bitte erneut (F5), da sonst noch die veraltete Variante ausgeführt wird!

## Oberfläche

Erstellen Sie nun eine neue Web-Anwendung (Datei\Neu\Website) und legen Sie als Speicherort "Dateisystem" fest.

Auch hier fügen Sie zunächst einen Webverweis auf unseren Webdienst BestellService über den Projektmappen-Explorer hinzu.

Öffnen Sie nachfolgend Default.aspx und entwerfen Sie eine Oberfläche nach dem Vorbild der folgenden Abbildung.

HINWEIS: Alle Steuerelemente werden mit Hilfe von HTML-Tabellen positioniert, so passt sich das Layout automatisch der Fenstergröße des Browsers an:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1382_0.png)

Nach Einfügen der Controls wenden wir uns zunächst der ObjectDataSource zu. Öffnen Sie über das Aufgabenmenü zunächst den Konfigurationsassistenten und wählen Sie als Geschäftsobjekt unseren Webdienst aus.

Nachfolgend können Sie die SELECT-Methode bestimmen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1382_1.png)

Als Update-Methode können Sie die neu erstellte Webdienst-Methode setBestellung auswählen. Im letzten Assistenten-Schritt legen Sie noch fest, aus welchen Steuerelementen die Parameter für die Select-Methode ausgelesen werden:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1383_0.png)

Nach dem Schließen des Assistenten müssen wir uns noch um die Update-Methode bzw. die Update-Parameter kümmern. Dazu editieren Sie bitte die Eigenschaft UpdateParameters:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1383_1.png)

Der Wert für den Parameter KuNr bestimmt sich aus dem SelectedValue des GridView. Die Bemerkung selbst wird vom GridView automatisch als Parameter übergeben.

Zur korrekten Übergabe des SelectedValue ist es jedoch erforderlich, die Eigenschaft DataKeyNames (GridView) auf KuNr zu setzen.

Leider müssen wir uns bei Verwendung der ObjectDataSource selbst um das Erstellen der gewünschten GridView-Spalten kümmern. Rufen Sie dazu den Feld-Editor über das Aufgabenmenü auf und fügen Sie drei BoundFields (für die Felder Datum, Nettobetrag und Bemerkung) sowie ein CommandField (Bearbeiten, Abbruch ...) hinzu (siehe folgende Abbildung).

HINWEIS: Nur die Spalte Bemerkung wird mit ReadOnly=False deklariert, alle anderen Spalten sollen schreibgeschützt bleiben.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1384_0.png)

## Quelltext

Nach dem Entwurf der Oberfläche kommt auf Sie nun der "umfangreiche" Quellcode¹ zu:

```
public partial class _Default : System.Web.UI.Page
{
```

¹ Damit Sie die einzig nötige Quellcodezeile auch finden, haben wir diese fett hervorgehoben.

Nach dem Ändern der Eingabewerte (Parameter) können Sie so einen Refresh für das GridView auslösen:

```
protected void Button_Click(object sender, EventArgs e)
{
    ObjectDataSource1.Select();
}
...
}
```

## Test

Nach dem Start wird bereits die erste Auswahl (basierend auf den Defaultwerten in den Textboxen) angezeigt:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1385_0.png)

Auch das Editieren/Aktualisieren ist problemlos möglich:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1385_1.png)

## R481 Einen Webverweis aktualisieren

Während der Entwicklungsphase von Webdienst-Clients macht sich oft ein mehrfaches Hin und Her zwischen Client- und Server-Projekt erforderlich. Damit der Client die Änderungen am Server auch "mitbekommt", müssen Sie den Webverweis immer wieder aktualisieren. Klicken Sie dazu im Projektmappen-Explorer des Webdienstclients mit der rechten Maustaste auf den entsprechenden Eintrag und wählen Sie im Kontextmenü den Eintrag Webverweis aktualisieren.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1386_0.png)

## R482 Authentifikation für Webdienste nutzen

Stehen Sie vor der Aufgabe, den Zugriff auf den Webservice auf einen bestimmten Personenkreis zu beschränken, können Sie (wie bei einer normalen Webanwendung) die Dienste des IIS in Anspruch nehmen. Es genügt, wenn Sie den Zugriff auf das entsprechende Webverzeichnis mit Hilfe des IIS beschränken:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1386_1.png)

An Ihrer Anwendung müssen Sie keine Änderungen vornehmen. Rufen Sie jetzt einen so geschützten Webservice auf, erscheint für Ihre Client-Anwendung die folgende Meldung:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1387_0.png)

Ihrem Webservice fehlen jetzt die erforderlichen Anmeldeinformationen, diese können Sie wie folgt übergeben:

```
csharp
private void Form1_Load(object sender, EventArgs e)
{
    localhost.Service ws = new localhost.Service();
}
```

Die Credentials festlegen:

```
csharp
ws.Credentials = new System.Net.NetworkCredential("WebUser", "geheim");
Text = ws.HelloWorld(); // Methodenaufruf
}
```

## R483 Caching in Webdiensten realisieren

Sicher sind auch Sie schon mal der Versuchung erlegen, im eigentlich zustandslosen Webservice Daten zwischenspeichern. Sei es, dass Sie unnötige Datenbankzugriffe vermeiden wollen, oder Sie wollen umfangreiche Berechnungen bei gleichen Parametern nicht mehrfach ausführen.

Für beide Aufgabenstellungen bieten sich Caching-Lösungen an, die Sie ohne großen Aufwand auch in Ihre Projekte übernehmen können.

### WebMethodAttribute.CacheDuration

Die wohl einfachste Lösung bietet sich durch Verwendung eines zusätzlichen Attributs für die Webmethode an.

BEISPIEL: Der Rückgabewert der Methode HelloWorld soll für 60 Sekunden zwischengespeichert werden.

```
csharp
[WebMethod(CacheDuration=60)]
public string HelloWorld()
{
```
