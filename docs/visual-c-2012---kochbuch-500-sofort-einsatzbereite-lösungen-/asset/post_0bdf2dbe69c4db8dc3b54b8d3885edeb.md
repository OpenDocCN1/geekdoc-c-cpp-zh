
## Quelltext

```
using System.Xml;
using System.Xml.XPath;
public partial class Form1 : Form
{
    private void button2_Click(object sender, EventArgs e)
    {

Objekt erzeugen:
    XmlWriter xw = XmlWriter.Create("Export.xml");

Prolog erzeugen:
    xw.WriteStartDocument();

Root-Element schreiben:
    xw.WriteStartElement("Telefonnummern");

Einzel-Elemente auflisten:
    for (int i = 0; i < ListBox1.Items.Count; i+=2)
    {
        xw.WriteStartElement("Ort");

Werte als Attribute speichern:
    xw.WriteAttributeString("Name", ListBox1.Items[i].ToString());
    xw.WriteAttributeString("Nummer", ListBox1.Items[i+1].ToString());

... und nie die schließenden Elemente vergessen!
        xw.WriteEndElement();    // für Ort

    xw.WriteEndElement();    // für Telefonnummern
    xw.WriteEndDocument();
    xw.Close();
}

Füllen der ListBox:
    private void Form1_Load(object sender, EventArgs e)
    {
        XmlReaderSettings myset = new XmlReaderSettings();
        myset.ConformanceLevel = ConformanceLevel.Fragment;
        myset.IgnoreWhitespace = true;
        XmlReader xr = XmlReader.Create("Telefon.xml", myset);
        while (xr.Read()) if (xr.Depth == 3) ListBox1.Items.Add(xr.Value);
    }
}
```

HINWEIS: Vergessen Sie nicht die Close-Methode, andernfalls kann es zu Problemen mit der exportierten Datei kommen (Lesefehler).

### Test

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

## R382 XML-Dokumente mit LINQ to XML erzeugen

Mit diesem Rezept wollen wir Ihnen eine LINQ to XML-Alternative zum Vorgängerrezept bieten, die sich durch wesentlich übersichtlicheren Code auszeichnet.

### Oberfläche

Sie brauchen lediglich ein Windows Form, eine ListBox und einen Button (Laufzeitansicht).

### Quelltext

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
{
    listBox1.Items.Add(x.Element("Ort").Value);
    listBox1.Items.Add(x.Element("Vorwahl").Value);
    }
}
```

Hier unsere Routine zum Sichern des ListBox-Inhalts:

```
private void button1_Click(object sender, EventArgs e)
{
}
```

Ein XDocument erzeugen (gleich mit Prolog, Kommentar und Root):

```
XDocument xd = new XDocument(
    new XDeclaration("1.0", "utf-8", "yes"),
    new XComment("Telefondatenbank"),
    new XElement("Vorwahlen"));
```

Wir holen uns die Root des Elements:

```
XElement xe = xd.Element("Vorwahlen");
```

Speichern der einzelnen ListBox-Zeilen als Attribute:

```
for (int i = 0; i < listBox1.Items.Count; i += 2)
    xe.Add(new XElement("Vorwahl",
    new XAttribute("Ort", listBox1.Items[i].ToString()),
    new XAttribute("Telefon", listBox1.Items[i + 1].ToString())));
```

Sichern der Daten:

```
xd.Save("Export.xml");
}
```

Das Ganze sieht schon recht stark nach XML aus und gibt die Datenstruktur bereits wieder. VB-Programmierer haben es an dieser Stelle noch etwas einfacher, da sie die XML-Fragmente gleich direkt in den Quellcode einfügen können und nicht erst Konstruktor-Aufrufe schachteln müssen.

### Test

Nach dem Start des Beispiels können Sie sich die erzeugte Datei Export.xml im Browser ansehen:

```
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<!-- Telefondatenbank -->
<Vorwahlen>
<Vorwahl Ort="Aarbergen" Telefon="06120" />
<Vorwahl Ort="Aßbüttel" Telefon="04892" />
<Vorwahl Ort="Abenberg (Mittelfranke)" Telefon="09178" />
<Vorwahl Ort="Abenberg-Wassermungenau" Telefon="09873" />
<Vorwahl Ort="Abensberg" Telefon="09443" />
```

## R383 Verzeichnisstruktur als XML-Dokument sichern

Geht es darum, Verzeichnisstrukturen in einer Datei abzubilden, bietet sich zwangsläufig das ebenfalls hierarchische XML-Format an. Ein kleines Beispielprogramm listet alle enthaltenen Dateien und Unterverzeichnisse in einem XML-Dokument auf und speichert dieses ab.

### Oberfläche

Ein Windows Form und ein Button.

### Quelltext

```
using System.IO;
using System.Xml;

public partial class Form1 : Form
{
}

Zunächst die zentrale Methode Directory2XML, die ein komplettes XmlDocument-Objekt zurück gibt (Übergebewert ist das zu durchsuchende Verzeichnis):
private XmlDocument Directory2XML(string path)
{
}

Ein neues Objekt erstellen:
XmlDocument xd = new XmlDocument();

Deklaration und Kommentar einfügen:
xd.PrependChild(xd.CreateXmlDeclaration("1.0", "", "yes"));
xd.AppendChild(xd.CreateComment("Pfad: " + path));

Das Root-Element erzeugen:
xd.AppendChild(xd.CreateElement("PATH"));
XmlElement root = xd.DocumentElement;
root.SetAttribute("Pfad", path);

Die Methode ScanDir aufrufen, diese arbeitet sich rekursiv durch alle Unterverzeichnisse:
ScanDir(path, ref root, ref xd);

Das komplette XmlDocument-Objekt zurück geben:
return xd;
}

Unser "Schniffler":
private void ScanDir(string path, ref XmlElement parent, ref XmlDocument doc)
{
XmlElement xe;
DirectoryInfo dir = new DirectoryInfo(path);

Für alle Verzeichniseinträge:
foreach (FileSystemInfo entry in dir.GetFileSystemInfos())
{

Directory- oder File-Element erzeugen:
if ((entry.Attributes & FileAttributes.Directory) != 0)
xe = doc.CreateElement("directory");
else
xe = doc.CreateElement("file");

Attribute einfügen:
xe.SetAttribute("name", entry.Name);
xe.SetAttribute("attr", entry.Attributes.ToString());

Element in den Baum einfügen:
parent.AppendChild(xe);

Handelt es sich um ein Verzeichnis, rufen wir die Methode rekursiv auf:
if (xe.Name == "directory")
ScanDir(path + "\\" + entry.Name, ref xe, ref doc);
}
}

Die Verwendung:
private void button1_Click(object sender, EventArgs e)
{

XML-Dokument erzeugen:
XmlDocument xd = Directory2XML(Application.StartupPath);

XML-Dokument abspeichern:
xd.Save(Application.StartupPath + "\\directory.xml");

Anzeige im Browser:
System.Diagnostics.Process.Start(Application.StartupPath + "\\directory.xml");
}
}
```

### Test

Starten Sie das Programm und klicken Sie auf die Schaltfläche. Je nach Verzeichnisgröße kann es ein paar Sekunden dauern, bis der Browser erscheint:

```
<?xml version="1.0" standalone="yes" ?>
- <pfad: C:\Bücher\CD-Rezepte\XML\Dir2Xml\bin\Debug>
<PATH Pfad="C:\Bücher">
  <Kochbuch(CD-Rezepte\XML\Dir2Xml\bin\Debug>
    <directory name="test" attr="Compressed, NotContentIndexed">
      <directory name="Test_unter_Test" attr="Archive, Compressed, NotContentIndexed">
        <file name="BOOKOPEN.BMP" attr="Archive, Compressed, NotContentIndexed" />
        <file name="BRUSH.BMP" attr="Archive, Compressed, NotContentIndexed" />
        <file name="BRUSH.HI.BMP" attr="Archive, Compressed, NotContentIndexed" />
        <file name="BULBOFF.BMP" attr="Archive, Compressed, NotContentIndexed" />
        <file name="BULBON.BMP" attr="Archive, Compressed, NotContentIndexed" />
      </directory>
      <directory name="ABORT.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="ALARM.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="ALARMING.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="ARROWDWN.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="ARROWLEFT.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="ARROWUPD.BMP" attr="Archive, Compressed, NotContentIndexed" />
      <file name="Dir2Xml.exe" attr="Archive, Compressed, NotContentIndexed" />
      <file name="Dir2Xml.pdb" attr="Archive, Compressed, NotContentIndexed" />
      <file name="Dir2Xml.vshost.exe" attr="Archive, Compressed, NotContentIndexed" />
      <file name="Dir2Xml.vshost.exe" attr="Archive, Compressed, NotContentIndexed" />
      <file name="Dir2Xml.pdb" attr="Archive, Compressed, NotContentIndexed" />
      <file name="directory.xml" attr="Archive, Compressed, NotContentIndexed" />
    </PATH>
```

Hier können Sie auch sehr schön die Verzeichnisstruktur bewundern.

## R384 Binäre Daten in einem XML-Dokument speichern

Dass Texte in XML-Dateien gespeichert und auch wieder gelesen werden können, dürfte Ihnen bekannt sein. Was aber, wenn Sie auch binäre Daten wie Grafiken, Sound etc. in den Dokumenten sichern und natürlich auch wieder lesen wollen?

Das vorliegende Rezept soll darauf eine Antwort geben.

### Oberfläche

Nur ein Windows Form mit zwei Buttons.

### Quelltext

```
using System.Xml;
using System.IO;
public partial class Form1 : Form
{
```

Zunächst erzeugen wir eine neue XML-Datei und speichern darin die Grafik "alarm.bmp":

```
private void button1_Click(object sender, EventArgs e)
{
```
