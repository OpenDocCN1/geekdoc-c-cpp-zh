```
ListBox2.Items.Clear();
XmlReaderSettings myset = new XmlReaderSettings();
myset.ConformanceLevel = ConformanceLevel.Fragment;
myset.IgnoreWhitespace = true;
XmlReader xr = XmlReader.Create("Telefon.xml", myset);
```

Gehe zum nächsten Element "Ort".

```
while (xr.ReadToFollowing("Ort"))
{
}
```

Weiterlesen bis zum Text-Inhalt:

```
xr.Read();
```

Wert anzeigen:

```
ListBox2.Items.Add(xr.Value);
}
}
}
```

# Bemerkung

Was und wie wird eigentlich beim Read gelesen? Die Antwort ist schnell gefunden, wenn Sie das obige Beispiel etwas abändern:

```
while (xr.Read())
{
Debug.Print(xr.NodeType + " " + xr.Name + " " + xr.Value);
}
```

Verzeichnen Sie auf das Filtern und lassen Sie sich zusätzlich NodeType und Name anzeigen, erhalten Sie folgende Ausgaben (zur besseren Übersicht haben wir diese etwas eingerückt):

```
XmlDeclaration xml version="1.0" encoding="UTF-8"
Element dataroof
Element Telefon
Element Ort
Text Aarbergen
EndElement Ort
Element Vorwahl
Text 06120
EndElement Vorwahl
EndElement Telefon
Element Telefon
Element Ort
Text Asbüttel
EndElement Ort
Element Vorwahl
Text 04892
```