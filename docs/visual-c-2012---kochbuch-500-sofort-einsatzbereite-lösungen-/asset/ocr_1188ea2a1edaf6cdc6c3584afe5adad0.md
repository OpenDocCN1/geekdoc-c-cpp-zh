```
```csharp
Directory.CreateDirectory(dirName);
fName = dirName + "\\" + fName; // vollständiger Dateiname
FileStream fs = File.Open(fName, FileMode.Create);
byte b = 0;
Random rnd = new Random();
for (int i = 0; i < len; i++) // Datei mit zufälligen Zeichen füllen
{
    b = (byte) rnd.Next(32, 127);
    fs.WriteByte(b);
}
fs.Close();
base.OnLoad(e);
}
```
```

# Klick auf die Start-Schaltfläche:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
    Cursor = Cursors.WaitCursor; // Mauscursor ändert sein Aussehen
    textBox1.Text = String.Empty;
    textBox1.Refresh();
}
```
```

# Datei öffnen:

```
```csharp
FileStream fs = File.Open(fName, FileMode.Open);
```
```

# Dateigröße ermitteln und Maximalwert setzen:

```
```csharp
progressBar1.Maximum = (int) fs.Length;
progressBar1.Step = 1; // Schrittweite
string txt = String.Empty; // Zeichenpuffer
int buf = 0;
```
```

# Byteweises Einlesen der Datei in einer Schleife:

```
```csharp
do
{
    buf = fs.ReadByte();
    if (buf == -1) break; // Dateiende ist erreicht
    txt += (char)buf;
    progressBar1.PerformStep(); // Fortschrittsbalken rück weiter vor
} while (true);
textBox1.Text = txt;
fs.Close();
progressBar1.Value = 0; // Fortschrittsbalken zurücksetzen
Cursor = Cursors.Default;
}
```
```

Beim Schließen des Formulars wird das angelegte temporäre Verzeichnis (natürlich inklusive der darin enthaltenen Datei) gelöscht:

```
```csharp
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
```
```