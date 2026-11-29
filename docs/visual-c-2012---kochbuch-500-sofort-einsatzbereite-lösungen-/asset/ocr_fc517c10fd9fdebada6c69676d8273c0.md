# LINQ-Abfrage 2: Selektierte Datensätze lesen

Wenn zum Beispiel alle Personen aus UK ermittelt werden sollen, so ist obige LINQ-Abfrage durch die folgende zu ersetzen:

```
var query = from pers in
(from line in File.ReadAllLines("Test1.csv")
let personalRecord = line.Split(',')
select new
{
Vorname = personalRecord[0],
Nachname = personalRecord[1],
Funktion = personalRecord[2],
Ort = personalRecord[3],
Land = personalRecord[4]
})
where pers.Land == "UK"
select pers;
```

# Test

Unmittelbar nach Start der Anwendung sehen Sie die Ergebnisse der Abfrage:

![](bbox=[0.11, 0.505, 0.58, 0.625])

Jetzt können Sie nach Belieben mit weiteren LINQ-Abfragen experimentieren. Wenn Sie zum Beispiel die where-Klausel ersetzen durch

```
where pers.Function.Contains("manager")
```

... dann selektieren Sie alle Personen, in deren Funktion die Bezeichnung "manager" enthalten ist.

# Bemerkungen

+   Beachten Sie, dass all diese Abfragen mit LINQ to Objects möglich sind, d.h., Sie brauchen dazu keine weiteren LINQ-Flavours wie LINQ to SQL oder LINQ to Entities zu bemühen.

+   Dass obige Lösung nur einen rudimentären Einstieg in den Datenimport darstellt, dürfte klar sein.