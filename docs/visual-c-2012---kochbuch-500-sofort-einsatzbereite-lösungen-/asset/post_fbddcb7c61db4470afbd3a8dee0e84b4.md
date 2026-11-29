
| KundenCode | Firma | Kontaktperson | Funktion | Strasse | Ort |
|---|---|---|---|---|---|
| [KundenCode] | [Firma] | [Kontaktperson] | [Funktion] | [Strasse] | [Ort] |

## ReportViewer anbinden

Setzen Sie einen ReportViewer auf das Startformular Form1. Um ihn mit dem Report und mit der Datenquelle zu verbinden, verwenden Sie diesmal allerdings nicht das Aufgaben-Menü des ReportViewers, sondern erledigen das per Code:

```
using Microsoft.Reporting.WinForms;
...
public partial class Form1 : Form
{
    private void Form1_Load(object sender, EventArgs e)
    {
    }
```

Eine Instanz des typisierten DataSets erzeugen:

```
NordwindDataSet mwDS = new NordwindDataSet();
```

Anstatt der Datenbank Nordwind.mdb wird das DataSet diesmal ressourcenschonend aus der Datei Kunden.xml befüllt, die sich im Projektverzeichnis befindet:

```
mwDS.ReadXml("Kunden.xml");
```

Eine BindingSource-Komponente für die Kunden-Tabelle erzeugen:

```
BindingSource kundenBindingSource = new BindingSource();
kundenBindingSource.DataSource = mwDS;
kundenBindingSource.DataMember = "Kunden";
```

Eine Report-Dateienquelle erzeugen, der im Konstruktor übergebene Namen entspricht der Bezeichnung im Dialog Berichtsdatenquellen (Menü Bericht/Datenquellen...) des Report-Designers:

```
ReportDataSource rds1 = new ReportDataSource("NordwindDataSet_Kunden");
```

Der Report-Datenquelle die BindingSource zuweisen und zum Report hinzufügen:

```
rds1.Value = kundenBindingSource;
reportViewer1.LocalReport.DataSources.Add(rds1);
```

Den ReportViewer mit seiner Report-Ressource verbinden:

```
reportViewer1.LocalReport.ReportEmbeddedResource =
    "WindowsFormsApplication1.Kunden.rdlc";
this.reportViewer1.RefreshReport();
}
}
```

### Test

Das Ergebnis ist die folgende Berichtsvorschau, wie sie im Wesentlichen dem Vorgängerrezept entspricht:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1417_0.png)

## R491 Im Bericht sortieren

Dieses Rezept zeigt zwei Varianten, die zu einer sortierten Anzeige im Bericht führen. Neben der einfachen Lösung, bei der die Sortierfolge bereits zur Entwurfzeit einmalig fest eingestellt wird, zeigen wir, dass man unter Verwendung eines Parameters die Sortierfolge auch erst zur Laufzeit festlegen kann.

### Vorbereitungen

Für den Reportentwurf muss eine Datenquelle NordwindDataSet mit der Tabelle Bestellungen zur Verfügung stehen. Das Erstellen einer solchen Datenquelle (mit oder ohne Assistentenhilfe) wurde bereits in den beiden Vorgängerrezepten ausführlich beschrieben.

### Oberfläche

Auf dem Startformular Form1 finden ein ReportViewer und eine ComboBox ihren Platz. Füllen Sie die Items-Auflistung der ComboBox mit einigen Spaltenbezeichnungen, nach denen sortiert werden soll.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1418_0.png)

Fügen Sie einen Bericht Bestellungen.rdlc hinzu, den Sie mit einer Tabelle ausstatten, die Sie (über den Assistenten) mit der Datenquelle verbinden.

| Bestell Nr | Kunden Code | Bestelldatum | Frachtkosten | Empfaenger |
|---|---|---|---|---|
| [BestellNr] | [KundenCode] | [Bestelldatum] | [Frachtkosten] | [Empfaenger] |

### Feste Sortierfolge

Das Einstellen einer festen Sortierfolge ist überhaupt kein Problem. Das Report-Steuerelement Tabelle verfügt über ein Kontextmenü Tablix-Eigenschaften..., mit welchem der mehrseitige Dialog "Tablix-Eigenschaften" aufgerufen wird. Auf der Seite "Sortierung" haben Sie die Möglichkeit, die Spalte(n) und die Richtungen festzulegen, nach denen sortiert werden soll.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1419_0.png)

### Sortierfolge zur Laufzeit ändern

Wollen Sie aber erst zur Laufzeit die Sortierfolge bestimmen, so kommen Sie nicht um die Definition eines Parameters herum. Klicken Sie dazu mit der rechten Maustaste auf den Parameter-Knoten im Dialog Berichtsdaten (Menü Ansicht\Berichtsdaten).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1419_1.png)

HINWEIS: Der Menüpunkt Berichtsdaten steht nur bei geöffnetem Report-Designer zur Verfügung. Falls er dennoch fehlt, klicken Sie einfach auf die Oberfläche des Report-Designers.

Tragen Sie im Dialog Berichtparametereigenschaften für den Namen prmSortField und den Datentyp Text ein und klicken Sie die OK-Schaltfläche.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1420_0.png)

Öffnen Sie nun den Dialog "Tablix-Eigenschaften" über das entsprechende Kontextmenü der Tabelle und wählen Sie die Seite Sortierung. In die Spalte Ausdruck tragen Sie diesmal jedoch keinen der per Klickbox angebotenen Werte ein (siehe oben), sondern öffnen den Ausdruckseditor. Tippen Sie den folgenden Ausdruck ein, der unter Verwendung der Switch-Funktion eine vom Wert des Parameters prmSortField gesteuerte Auswahl zwischen drei Sortiermöglichkeiten vornimmt:

```
=Switch(Parameters!prmSortField.Value = "BestellNr", Fields!BestellNr.Value,
Parameters!prmSortField.Value = "KundenCode", Fields!KundenCode.Value,
Parameters!prmSortField.Value = "Frachtkosten", Fields!Frachtkosten.Value)
```

### Quellcode

```
...
using Microsoft.Reporting.WinForms;
...
public partial class Form1 : Form
{
    ...
```

Beim Laden des Formulars werden die üblichen Routineaktivitäten durchgeführt:

```
private void Form1_Load(object sender, EventArgs e)
{
    NordwindDataSet rwdS = new NordwindDataSet();
    rwdS.ReadXml("Bestellungen.xml");
    ReportDataSource rds1 = new ReportDataSource("NordwindDataSet_Bestellungen");
    rds1.Value = rwdS.Bestellungen;
    reportViewer1.LocalReport.DataSources.Add(rds1);
    reportViewer1.LocalReport.ReportEmbeddedResource =
        "WindowsFormsApplication1.Einstellungen.rdlc";
}
comboBox1.SelectedIndex = 0;
```

Zum Kern des Rezepts kommen wir jetzt, denn der Parameter wird in der ComboBox ausgewählt und zugewiesen, anschließend wird die Report-Anzeige aktualisiert:

```
private void comboBox1_SelectedValueChanged(object sender, EventArgs e)
{
    ReportParameter[] prms = { new ReportParameter("prmSortField", comboBox1.Text) };
    reportViewer1.LocalReport.SetParameters(prms);
    this.reportViewer1.RefreshReport();
}
```

### Test

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1421_0.png)

## R492 Im Bericht filtern

Ein Bericht soll die von einem bestimmten Kunden aufgegebenen Bestellungen anzeigen, wobei vorher der KundenCode vom Anwender abzufragen ist. Außerdem soll es möglich sein, nur die Bestellungen aufzurufen, deren Frachtkosten einen bestimmten Betrag überschreiten.

Ähnlich wie beim Sortieren (siehe Vorgängerrezept) haben wir hier zwei Möglichkeiten: unveränderliches Filter oder flexibles Filter unter Verwendung eines Parameters. Letztere Variante soll Gegenstand dieses Rezepts sein.

### Oberfläche

Auf dem Startformular Form1 finden ein ReportViewer, eine ComboBox und eine TextBox ihren Platz. Füllen Sie die Items-Auflistung der ComboBox mit einigen KundenCodes.

Fügen Sie einen Bericht Bestellungen.rdlc hinzu, den Sie mit einem Textfeld und einer Tabelle ausstatten.

### Datenquelle

Für den Reportentwurf muss eine Datenquelle NordwindDataSet mit der Tabelle "Bestellungen" zur Verfügung stehen. Das Befüllen dieser Tabelle mit Daten erfolgt am einfachsten aus einer Datei Bestellungen.xml, die sich im Projektverzeichnis befindet.

### Parameterdefinition

Das Hinzufügen von Parametern erfolgt über das Fenster Berichtsdaten (Menü Ansicht/Berichtsdaten/Parameter).

> **HINWEIS**: Das Fenster Berichtsdaten steht nur bei geöffnetem Report-Designer zur Verfügung. Falls es dennoch fehlt, klicken Sie einfach auf die Oberfläche des Report-Designers.

Wir benötigen zwei Parameter.

- Wählen Sie das Kontextmenü Parameter hinzufügen ... und tragen Sie die Eigenschaften Name = prmKuCode und Datentyp = Text ein.
- Gleiches wiederholen Sie für den Parameter prmMinFK (ebenfalls Text-Datentyp).

### Parameter in den Berichtsentwurf einbauen

Der Parameter prmKuCode wird an zwei Stellen im Bericht benötigt: zum Anpassen der Überschrift und zum Filtern des Tabelleninhalts.

Um den Parameter in die Überschrift des Berichts (oberes Textfeld) einzubauen, rufen Sie über das Kontextmenü des Ausdrucks-Editor auf und tragen den folgenden Ausdruck ein:

```
="Bestellungen von " & Parameters!prmKuCode.Value
```

Markieren Sie dann die Tabelle und wählen Sie das Kontextmenü Tablix-Eigenschaften... . Auf der Filter-Seite des Dialogs Tablix-Eigenschaften sind, mit Unterstützung des Ausdrucks-Editors, die folgenden Werte zuzuweisen:

```
Ausdruck: =Fields!kunde.Value
Operator: =
Wert: =Parameters!prmKuCode.Value
```

Das Dialogfenster dürfte dann wie in der folgenden Abbildung aussehen.

Gleichermaßen verfahren Sie mit dem Parameter prmMinFK:

```
Ausdruck: =Val(Fields!Frachtkosten.Value)
Operator: >=
Wert: =Val(Parameters!prmMinFK.Value)
```
