# R383 Verzeichnisstruktur als XML-Dokument sichern

Geht es darum, Verzeichnisstrukturen in einer Datei abzubilden, bietet sich zwangsläufig das ebenfalls hierarchische XML-Format an. Ein kleines Beispielprogramm listet alle enthaltenen Dateien und Unterverzeichnisse in einem XML-Dokument auf und speichert dieses ab.

# Oberfläche

Ein Windows Form und ein Button.

# Quelltext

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
```