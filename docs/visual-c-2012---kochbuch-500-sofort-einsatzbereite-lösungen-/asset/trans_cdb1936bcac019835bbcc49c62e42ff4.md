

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

注意：不要忘记 Close 方法，否则可能导致导出文件出现问题（读取错误）。

### Test

程序启动后，请单击按钮保存数据。新生成的 XML 文件位于应用程序目录中：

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

本示例将为您提供前一个示例的 LINQ to XML 替代方案，其代码更加清晰易读。

### Oberfläche

您只需一个 Windows 窗体、一个 ListBox 和一个 Button（运行时视图）。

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

以下是保存 ListBox 内容的例程：

```
private void button1_Click(object sender, EventArgs e)
{
}
```

创建 XDocument（同时包含序言、注释和根元素）：

```
XDocument xd = new XDocument(
    new XDeclaration("1.0", "utf-8", "yes"),
    new XComment("Telefondatenbank"),
    new XElement("Vorwahlen"));
```

获取元素的根节点：

```
XElement xe = xd.Element("Vorwahlen");
```

将 ListBox 的各行保存为属性：

```
for (int i = 0; i < listBox1.Items.Count; i += 2)
    xe.Add(new XElement("Vorwahl",
    new XAttribute("Ort", listBox1.Items[i].ToString()),
    new XAttribute("Telefon", listBox1.Items[i + 1].ToString())));
```

保存数据：

```
xd.Save("Export.xml");
}
```

整体看起来已经非常像 XML，并已反映出数据结构。VB 程序员在这里更有优势，因为他们可以直接将 XML 片段插入源代码，而无需嵌套构造函数调用。

### Test

启动示例后，您可以在浏览器中查看生成的 Export.xml 文件：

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

当需要将目录结构映射到文件中时，同样具有层次结构的 XML 格式是必然的选择。一个小型示例程序会列出 XML 文档中包含的所有文件和子目录，并将其保存。

### Oberfläche

一个 Windows 窗体和一个 Button。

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

启动程序并单击按钮。根据目录大小，浏览器出现可能需要几秒钟：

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

在这里，您也可以很好地欣赏目录结构。

## R384 Binäre Daten in einem XML-Dokument speichern

相信您已经知道文本可以保存在 XML 文件中并重新读取。但是，如果您也想保存图形、声音等二进制数据，并且自然也要重新读取，该怎么办呢？

本示例将对此给出答案。

### Oberfläche

仅一个带有两个 Buttons 的 Windows 窗体。

### Quelltext

```
using System.Xml;
using System.IO;
public partial class Form1 : Form
{
```

首先，我们创建一个新的 XML 文件，并在其中保存图形 "alarm.bmp"：

```
private void button1_Click(object sender, EventArgs e)
{
```

