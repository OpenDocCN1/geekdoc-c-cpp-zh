```
binWriter.Write(pliste[i].vorName);
binWriter.Write(pliste[i].nachName);
binWriter.Write(pliste[i].geburt.ToShortDateString());
binWriter.Write(pliste[i].student);
}
binWriter.Flush(); // Puffer -> Disk
binWriter.Close();
wStream.Close();
}
```

Beim Schließen des Formulars wird das FormClosing-Event ausgelöst. Wir verwenden es, um den Arrayinhalt automatisch zu sichern:

```
private void Form1_FormClosing(object sender, FormClosingEventArgs e)
{
    speichern(); // aktuellen Datensatz im Array sichern
    writeFile(); // Arrayinhalt in Datei abspeichern
}
```

# Test

Sie brauchen sich um das Öffnen und Speichern Ihrer Datei nicht zu kümmern. Falls noch keine Datei vorhanden ist, wird eine neue bei Programmstart angelegt. Bei Beenden des Programms wird automatisch gespeichert.

> HINWEIS: Denken Sie immer daran, dass ein neuer Eintrag erst nach dem Weiterblättern in das Personalarray übernommen wird.

# Bemerkungen

+   - Sie finden die Datei Personal.dat im bin\Debug-Unterverzeichnis des Projektordners.
+   - Der in diesem Programm verwendete strukturierte Datentyp (struct Person) kann als Vorläufer einer Klasse betrachtet werden. Der fortschrittliche Programmierer wird lieber mit einer Klasse (class CPerson) statt mit einer Struktur arbeiten, siehe
+   - R360 Serialisierte Objekte in einer Datei ablegen

# R360 Serialisierte Objekte in einer Datei ablegen

Dieses Rezept zeigt, wie man komplette Objekte serialisieren und als Datei abspeichern kann. Ausgangsbasis ist das Vorgänger-Rezept

+   - R359 Eine sequenzielle Datei lesen und schreiben