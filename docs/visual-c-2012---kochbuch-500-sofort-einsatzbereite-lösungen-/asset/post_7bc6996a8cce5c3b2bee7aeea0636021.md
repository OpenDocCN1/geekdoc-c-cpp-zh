
## Parameter an den Bericht übergeben

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1423_0.png)

```
using Microsoft.Reporting.WinForms;
```

```
public partial class Form1 : Form
{
 ...
}
```

Beim Laden des Formulars wird die Datenquelle auf übliche Weise instanziiert und gefüllt:

```
private void Form1_Load(object sender, EventArgs e)
{
    NordwindDataSet rds = new NordwindDataSet();
    rds.ReadXml("Bestellungen.xml");
    ReportDataSource rds1 = new ReportDataSource("NordwindDataSet_Bestellungen");
    rds1.Value = rds.Bestellungen;
    reportViewer1.LocalReport.DataSources.Add(rds1);
    reportViewer1.LocalReport.ReportEmbeddedResource =
        "WindowsApplication1.Bestellungen.rdlc";
    comboBox1.SelectedIndex = 0;
    textBox1.Text = "9";
}
```

Die folgende Methode übernimmt die Übergabe der beiden Parameter an den Report:

```
private void setParameters()
{
    ReportParameter[] prms = { new ReportParameter("prmKvCode", comboBox1.Text),
        new ReportParameter("prmMwFK", textBox1.Text) };
    reportViewer1.LocalReport.SetParameters(prms);
    this.reportViewer1.RefreshReport();
}
```

Der Aufruf der Methode setParameters erfolgt nach Auswahl eines Kunden in der ComboBox oder mit Eingabe eines neuen unteren Grenzwerts für die Frachtkosten in die TextBox:

```
private void comboBox1_SelectedValueChanged(object sender, EventArgs e)
{
    setParameters();
}

private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if ((e.KeyCode == Keys.Enter) && ((sender as TextBox).Text != String.Empty))
        setParameters();
}
```

### Test

Ob Sie einen anderen Kunden auswählen oder einen neuen Minimalbetrag eingeben ist egal – der Report wird sofort aktualisiert.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1424_0.png)

## R493 Weitere Tipps & Tricks

### Trennlinien in Tabellen realisieren

Ein Linie-Element ist innerhalb einer Tabelle ist nicht zulässig, setzen Sie stattdessen die Border-Style-Eigenschaft Top oder Bottom der Textfelder einer Zeile auf Solid.

| 10308 | ANATR | 18.09.1996 | 1,61 € | Ana Trujillo Emparedados y helados |
| 10625 | | 08.08.1997 | 43,90 € | Ana Trujillo Emparedados y helados |
| 10759 | | 28.11.1997 | 11,99 € | Ana Trujillo Emparedados y helados |
| 10926 | | 04.03.1998 | 39,92 € | Ana Trujillo Emparedados y helados |
| | | | 97,42 € | |

### Währungsformatierung

Setzen Sie im Eigenschaftenfenster des Textfeldes die Format-Eigenschaft auf “c”.

### Datumsformatierung

Setzen Sie im Eigenschaftenfenster des Textfeldes die Format-Eigenschaft auf “d”.

### Wechselnde Zeilenfarben zuweisen

Markieren Sie die komplette Detailzeile durch Klick auf den linken breiten grauen Rand der Tabelle und öffnen Sie das Eigenschaftenfenster (F4). Tragen Sie für die Eigenschaft Background-Color den folgenden Ausdruck ein, damit die Zeilenfarbe zwischen Weiß und Hellgelb wechselt:

```
=IIf(RowNumber(Nothing) mod 2, "White", "#ffffc8")
```

| 10643 | ALFKI | 25.08.1997 | 29,46 € | Alfred's Futterkiste |
| 10692 | | 03.10.1997 | 61,02 € | Alfred's Futterkiste |
| 10702 | | 13.10.1997 | 23,94 € | Alfred's Futterkiste |
| 10835 | | 15.01.1998 | 69,53 € | Alfred's Futterkiste |
| 10952 | | 16.03.1998 | 40,42 € | Alfred's Futterkiste |
| 11011 | | 09.04.1998 | 1,21 € | Bottom-Dollar Markets |
| | | | 225,58 € | |

### Anzeige von True und False in Boolean-Feldern vermeiden

```
=IIf(Fields!dsbg.Value, "x", "")
```

... erzeugt anstatt True ein Kreuzchen, ansonsten leer.

### Anzeige von Nullwerten unterdrücken

```
=IIF(Fields!Abgang.Value, "ja", "nein")
```

... erzeugt ja/nein anstatt True/False.

### Abstand zwischen zwei Tabellenspalten vergrößern

Haben Sie z.B. ein Textfeld für die Spalte Bemerkung mit TextAlign = Left, gibt es kaum Abstand zur Vorgängerspalte. Tragen Sie aber in dieses Textfeld den folgenden Ausdruck ein:

```
=Space(10) + Fields!Bemerkung.Value
```

... beginnt der Text jetzt 10 Leerzeichen weiter rechts, was der Übersichtlichkeit zugute kommt.

### Die lästigen Sekunden beseitigen

```
=Format(Fields!Datum.Value, "dd/MM/yy HH:mm")
```

... liefert z.B. 28.11.12 10:45.

### Nachkommastellen festlegen

```
=Format(Fields!Liter.Value, "#0.00")
```

... zeigt 2 Nachkommastellen und mindestens eine Vornull an, z.B. 0,20.

### Werte berechnen und formatieren

```
=Format(Fields!Brutto.Value / (1 + Fields!MwSt.Value / 100), "#,##0.00 Euro")
```

... berechnet Netto aus Brutto und MwSt (0, 7, 19) und liefert z.B. 12.345,67 Euro.

### Weitere Informationen zu den Microsoft Reporting Services

Umfangreichere Beispiele und mehr Infos zur Microsoft Report-Technologie (z.B. das Auswerten von Report-Ereignissen und das Erstellen von Unterberichten und Rechnungsformularen) finden Sie in unserem Buch [Datenbankprogrammierung mit Visual C# 2012].

## Komplexbeispiele

In diesem Kapitel stellen wir Ihnen einige praxistaugliche Anwendungen vor, die Ihnen auch Quelle für eigene Inspirationen sein sollen:

- Kleine Textverarbeitung (MDI-Fenster, Menüleisten, RichTextBox-Control, Drucken)
- Buchungssystem mit Random Access Datei (Dateizugriff, Streams, statische Klassen)
- FTP-Client (Up- und Download mit FtpWebRequest/ FtpWebResponse)
- Lösungsprogramm für lineare Gleichungssysteme nach dem Gauss-Algorithmus (Komponententwicklung, dynamische Arrays, Indexer)
- Rechner für komplexe Zahlen (OOP, Operatorenüberladung)
- Formel-Rechner mit dem CodeDOM (Codeprovider, Assemblies, Reflection, Grafik)
- Messwerterfassung mit der seriellen Schnittstelle (SerialPort-Control)

Die beschriebenen Anwendungen dienen nicht dem Selbstzweck, sondern sind "Trojanische Pferde", in denen anspruchsvollere .NET-Programmiertechniken unterhaltsam vermittelt werden sollen.

## R494 Kleines Textverarbeitungsprogramm

Diese Anwendung kann zwar kein ausgewachsenes Textverarbeitungsprogramm ersetzen, zeigt aber an einem durchgängigen Beispiel den Umgang mit MDI-Fenstern, zusammengesetzten Menüs, der RichTextBox sowie Datei- und Fontdialogen. Im zweiten Teil wird eine Druckausgabe hinzugefügt.

## MDI-Rahmenfenster

Unsere Applikation besteht aus zwei Formularen, dem MDI-Rahmenfenster und einem Kindfenster. Zunächst haben wir es nur mit dem Startformular *Form1* zu tun, denn das Kindfenster wird erst zur Laufzeit hinzugefügt und kann sich beliebig oft vermehren.

Die *IsMdiContainer*-Eigenschaft von *Form1* setzen wir auf *True*. Sie werden feststellen, dass sich die Hintergrundfarbe des Formulars ein wenig verdunkelt. Ändern Sie jetzt noch die *Name*-Eigenschaft in *MDIForm*.

Ziehen Sie aus dem Werkzeugkasten eine *MenuStrip*-Komponente auf das Formular und erstellen Sie im Menü-Editor die in der folgenden Abbildung bzw. Tabelle gezeigten Einträge:

| &Datei | &Fenster | &Hilfe |
| :--- | :--- | :--- |
| & Neu | & Nebeneinander | &Info |
| &Schließen | &Hintereinander | |
| - | | |
| & Beenden | | |

**HINWEIS:** Der Shortcut entsteht durch Voranstellen eines "&"-Zeichens.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1428_0.png)

menuStrip1

### MDI-Kindfenster

Obwohl wir in unserer Applikation mit mehreren Dokumenten bzw. MDI-Kindfenstern gleichzeitig arbeiten wollen, genügt es, wenn wir einen einzigen "Prototyp" entwerfen. Fügen Sie über *Projekt|Windows Form hinzufügen...* ein weiteres Formular (*Form2*) hinzu, dessen Namen Sie in *MDI-Child* ändern. Dort findet eine RichTextBox-Komponente ihren Platz, die nach Setzen ihrer Dock-Eigenschaft auf Fill das Fenster vollkommen ausfüllt.

> HINWEIS: Die RichTextBox ähnelt der TextBox, ist aber weitaus leistungsfähiger, da sie fast die Funktionalität eines kleinen Textverarbeitungsprogramms kapselt.

Schließlich fügen Sie noch eine MenuStrip-, eine ContextMenuStrip-, eine OpenFileDialog-, eine SaveFileDialog- und eine FontDialog-Komponente hinzu:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1429_0.png)

Der Menüentwurf für diese MainMenu-Komponente gestaltet sich etwas aufwändiger als der für das MDI-Rahmenfenster:

| &Datei | &Bearbeiten | &Zeichen |
| :--- | :--- | :--- |
| &Öffnen | &Ausschneiden | &Links |
| &Speichern | &Kopieren | &Rechts |
| S&peichern als ... | &Einfügen | Z&entriert |
| - | &Löschen | - |
| | - | &Font ... |
| | &Alles auswählen | |

> HINWEIS: Die Enabled-Eigenschaft des Eintrags Speichern sollten Sie zunächst auf False setzen, damit der Anwender gezwungen wird, der Datei zuerst einen Namen zuzuweisen (Speichern als ...).
