HINWEIS: Vergessen Sie nicht die Clase-Methode, andernfalls kann es zu Problemen mit der exportierten Datei kommen (Lesefehler).

# Test

Nach dem Programmstart klicken Sie bitte auf die Schaltfläche, um die Daten zu sichern. Die neu erzeugte XML-Datei finden Sie im Anwendungsverzeichnis:

```
<?xml version="1.0" encoding="utf-8" ?>
<Telefonnummern>
  <Ort Name="Aarbergen" Nummer="061207" />
  <Ort Name="Aßlar" Nummer="064492" />
  <Ort Name="Aßlar (Mittelfeld)" Nummer="09178" />
  <Ort Name="Abensberg-Wasserzell" Nummer="09873" />
  <Ort Name="Abensberg" Nummer="09443" />
  <Ort Name="Abenteheuer" Nummer="06782" />
  <Ort Name="Abbrode" Nummer="034779" />
  <Ort Name="Abstatt" Nummer="07062" />
  <Ort Name="Abtsgmünd" Nummer="07174" />
  <Ort Name="Abtswinds" Nummer="09307" />
  <Ort Name="..." Nummer="..." />
</Telefonnummern>
```

# R382 XML-Dokumente mit LINQ to XML erzeugen

Mit diesem Rezept wollen wir Ihnen eine LINQ to XML-Alternative zum Vorgängerrezept bieten, die sich durch wesentlich übersichtlicheren Code auszeichnet.

# Oberfläche

Sie brauchen lediglich ein Windows Form, eine ListBox und einen Button (Laufzeitansicht).

# Quelltext

```
Unterstützung für LINQ to XML:
using System.Xml.Linq;
...
public partial class Form1 : Form
{
...
private void Form1_Load(object sender, EventArgs e)
{
    XElement xe = XElement.Load("Telefon.xml");
    listBox1.Items.Clear();
    foreach (XElement x in xe.Elements())

```