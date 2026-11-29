Position im Memory.Stream auf Anfang zurück setzen:

```
stream.Seek(0, SeekOrigin.Begin);
```

Typisiertes DataSet instanziieren und Inhalt des MemoryStreams einlesen:

```
DataSet1 dsl = new DataSet1();
dsl.ReadXml(stream, XmlReadMode.InferSchema);
return dsl;
}
catch
{
return null; }
finally
{
if (stream != null) stream.Close(); }
```

Um die Methode ConvertUntypedToTypedDS zu testen, brauchen wir sowohl ein gefülltes untypisiertes als auch ein leeres typisiertes DataSet gleicher Struktur. Beide DataSets sollten allerdings nicht nur den Trialfall einer einzigen Tabelle abdecken, sondern zumindest aus zwei über eine Relation verknüpften Tabellen bestehen.

Zum Erzeugen des "normalen" DataSets verwenden wir die Methode getTestDS aus

+   R428 Ein ungebundenes DataSet erzeugen.

Diese Methode liefert ein DataSet mit den Tabellen Personen und Bestellungen, die über eine 1:n-Relation miteinander verknüpft sind. Der Fremdschlüssel PersNr aus der Tabelle Bestellungen zeigt auf den Primärschlüssel Nr der Tabelle Personen. Das entsprechende typisierte DataSet1 steht als Ergebnis von

+   R429 Ein typisiertes DataSet im Designer erzeugen

zur Verfügung.

Der Aufruf über die Start-Schaltfläche:

```
private void button1_Click(object sender, EventArgs e)
{
}
```

Gefülltes untypisierte DataSet holen:

```
DataSet ds = getTestDS();
```

Nun kann unser typisiertes DataSet befüllt werden:

```
DataSet1 dsl = ConvertUntypedToTypedDS(ds);
```

Datengetter mit typisiertem DataSet verbinden:

```
}
dataGrid1.DataSource = dsl;
}
}
```