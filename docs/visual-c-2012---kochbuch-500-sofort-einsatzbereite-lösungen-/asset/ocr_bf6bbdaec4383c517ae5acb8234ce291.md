# ## Bemerkungen

+   - Der Quellcode zum Formatieren von Datum und Währung bei Bestelldatum bzw. Frachtkosten wurde hier nicht mit abgedruckt (siehe Beispieldaten).

+   - Weitere Informationen zum Formatieren von Datums- und Währungsanzeigen siehe

+     - R422 Steuerelemente manuell an ein DataSet binden

# ## R425 Spalten und Zeilen im DataGridView formatieren

Verbinden Sie ein DataGridView durch Zuweisen seiner DataSource- bzw. DataMember-Eigenschaft mit einer Datenquelle, so werden standardmäßig alle Spalten der Datenquelle angezeigt. Wollen Sie bestimmte Spalten unterdrücken, deren Reihenfolge, Überschrift, Breite etc. verändern oder deren formatierte Anzeige erzwingen, so lässt sich das kaum auf die Schnelle erledigen.

Sie müssen zunächst die alte Spalte entfernen und dann eine neue Spalte, die Sie mit den gewünschten Format-Eigenschaften ausstatten, an das Datenfeld anbinden. Schließlich muss die fertige Spalte zum DataGridView hinzugefügt werden.

Ausgangspunkt für diese Demo ist Rezept

+   - R402 Eine Access-Auswahlabfrage aufrufen

welches die in Nordwind.mdb enthaltene Abfrage Umsätze nach Jahr benutzt.

# ## Oberfläche

Gestalten Sie eine Benutzerschnittstelle mit einem DataGridView, zwei TextBoxen und zwei Buttons (siehe Laufzeitansichten).

# ## Quellcode

Der hinter Button1 liegende Code hat lediglich die Aufgabe, das DataGridView mit Datensätzen zu füllen und wird deshalb nicht noch einmal aufgelistet (siehe Beispieldaten).

Der folgenden Methode wird ein DataGridView übergeben, welches eine Spalte Zwischensumme besitzt. Diese Spalte wird komplett neu erzeugt.

```
private void formatColumn(DataGridView dgv)
{
    if (dgv.Columns["Zwischensumme"] != null)
    {

```