Nun kann der Dateizugriff erfolgen:

```
```
FileStream rStream = new FileStream(pfad, FileMode.OpenOrCreate, FileAccess.Read);
BinaryFormatter binReader = new BinaryFormatter();
```
```

Die folgende Abfrage schließt eine neue erzeugte, also leere, Datei aus:

```
```
if (rStream.Length > 0)
```
```

Alle Datensätze durchlaufen:

```
```
for (int i = 0; i < pmax; ++)
```
```

Jedes Objekt wird aus der Datei gelesen, deserialisiert und im Array abgespeichert:

```
```
pliste[i] = (CPerson)binReader.Deserialize(rStream);
rStream.Close();
return pliste;
}
```
```

Das Pendant zur readFile- ist die writeFile-Methode:

```
```
public static void writeFile(Person[] pliste)
{
int pmax = pliste.Length;
FileStream wStream = new FileStream(pfad, FileMode.OpenOrCreate, FileAccess.Write);
BinaryFormatter binWriter = new BinaryFormatter();
```
```

Alle Datensätze des Arrays durchlaufen:

```
```
for (int i = 0; i < pmax; ++)
```
```

Objekt serialisieren und in Datei schreiben:

```
```
binWriter.Serialize(wStream, pliste[i]);
wStream.Close();
}
}
```
```

> HINWEIS: Wenn pmax vergrößert wird, muss vorher die alte Datei gelöscht werden!

# Die Verwaltung des Pattern

Fast haben wir es geschafft. Was noch fehlt ist die "Verdrahtung" des Observer-Pattern, d.h., die Registrierung der Observer beim Subjekt. Welche Eventhandler welcher Klasse sollen mit welchem Ereignis welcher Klasse verbunden werden?

Außerdem müssen die am Observer-Pattern beteiligten Klassen Form1 und CDateien noch instanziiert werden. All diese Verwaltungsaufgaben verlagert man am besten in eine separate Klasse, die den Nachrichtenaustausch koordiniert, wir nehmen dazu ein Formular MainForm, welches mit zwei CheckBox-Komponenten und einer Schaltfläche ausgestattet ist (siehe folgende Abbildung).