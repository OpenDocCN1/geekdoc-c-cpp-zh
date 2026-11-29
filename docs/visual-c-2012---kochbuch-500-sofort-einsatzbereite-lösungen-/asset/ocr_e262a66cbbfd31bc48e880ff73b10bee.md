```
binOut.Write(kunde.NachName);
binOut.Write(kunde.Saldo);
}
else
{
MessageBox.Show("Code muss zwischen 1 und " + recordCount.ToString() + "liegen!");
}
}
catch (FormatException)
{
MessageBox.Show("Falsche Eingabewerte");
}
lfdNr--;
```

Die beiden folgenden Anweisungen sind unbedingt erforderlich, da die Streams geschlossen werden müssen (ansonsten wäre z.B. ein nachfolgender Lesezugriff nicht möglich):

```
if ((binOut = null)) binOut.Close();
if ((lfdOut = null)) fileOut.Close();
}
```

Die Methode readRecordDirect(f) liest einen Record aus der Datei, wobei als Parameter der Kundencode übergeben wird. Da der Dateizeiger sofort an die richtige Stelle positioniert wird, kommen hier die Geschwindigkeitsvorteile von Random Access Dateien voll zur Geltung:

```
public static string[] readRecordDirect(string code)
{
FileStream fileEmp = new FileStream(fileName, FileMode.Open, FileAccess.Read);
BinaryReader binInp = new BinaryReader(fileEmp);
CRandomKunde kunde = new CRandomkunde();
string[] values = getStringArray(kunde); // Stringarray initialisieren
if (code = String.Empty)
try
{
lfdNr = Int32.Parse(code);
if ((lfdNr > 0) && (lfdNr <= recordCount))
{
```

# Positionierung des Datensatzgebers:

```
fileEmp.Position = (lfdNr - 1) * CRandomKunde.SIZE;
kunde.Code = binInp.ReadInt32();
kunde.Vorname = binInp.ReadString();
kunde.Nachname = binInp.ReadString();
kunde.Saldo = binInp.ReadDouble();
values = getStringArray(kunde);
}
}
```

```
catch
{ MessageBox.Show("Fehler!"); }
```