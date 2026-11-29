```
<?xml version="1.0" standalone="yes" ?>
- <pfad: C:\Bücher\CD-Rezepte\XML\Dir2Xml\bin\Debug>
<PATH Pfad="C:\Bücher">
  <Kochbuch(CD-Rezepte\XML\Dir2Xml\bin\Debug>
    <directory name="test" directory="Compressed, NotContentIndexed">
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

# # R384 Binäre Daten in einem XML-Dokument speichern

Dass Texte in XML-Dateien gespeichert und auch wieder gelesen werden können, dürfte Ihnen bekannt sein. Was aber, wenn Sie auch binäre Daten wie Grafiken, Sound etc. in den Dokumenten sichern und natürlich auch wieder lesen wollen?

Das vorliegende Rezept soll darauf eine Antwort geben.

# ## Oberfläche

Nur ein Windows Form mit zwei Buttons.

# ## Quelltext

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