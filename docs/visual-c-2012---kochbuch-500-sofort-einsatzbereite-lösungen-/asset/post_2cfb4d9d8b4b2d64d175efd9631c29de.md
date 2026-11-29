
{
    FtpWebRequest req = null;
    FtpWebResponse resp = null;
    try
    {
        req = (FtpWebRequest)WebRequest.Create(URL);
        req.Credentials = new NetworkCredential(lk, pw);
```

Die auszuführende Aktion festlegen:

```
req.Method = WebRequestMethods.Ftp.DeleteFile;
resp = (FtpWebResponse)req.GetResponse();
toolStripStatusLabel1.Text = "Datei wurde gelöscht!";
}
```

Der übliche Abgang:

```
catch (UriFormatException ex)
{
    toolStripStatusLabel1.Text = ex.Message;
}
catch (WebException ex)
{
    toolStripStatusLabel2.Text = ex.Message;
}
finally
{
    if (resp != null) resp.Close();
}
```

HINWEIS: Im Unterschied zum Auflisten, Hoch- und Herunterladen findet beim Löschen kein Datentransfer statt, d.h., diese Aktion läuft ausschließlich auf dem FTP-Server.

## Bedienfunktionen

Der Aufruf der Methoden bedarf wohl keiner besonderen Erläuterungen.

- Auflisten:

```
private void button1_Click(object sender, EventArgs e)
{
    listBox1.Items.Clear();
    listFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

- Auswahl in ListBox geändert:

```
private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    textBox1.Text = listBox1.SelectedItems[0].ToString();
}
```

- Download:

```
private void button2_Click(object sender, EventArgs e)
{
    downloadFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

### Upload:

```
private void button3_Click(object sender, EventArgs e)
{
    if (openFileDialog1.ShowDialog() == DialogResult.OK)
    {
        uploadFTP(openFileDialog1.FileName, textBox1.Text +
        Path.GetFileName(openFileDialog1.FileName),
        textBox2.Text, textBox3.Text);
    }
}
```

### Delete:

```
private void button4_Click(object sender, EventArgs e)
{
    if (MessageBox.Show("Wollen Sie die Datei wirklich löschen?", "Achtung",
    MessageBoxButtons.YesNo, MessageBoxIcon.Warning) == DialogResult.Yes)
        deleteFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

## Programmtest

Das Programm sollten Sie am besten nicht lokal, sondern mit Ihrer eigenen Homepage testen, die Sie sicher irgendwo bei einem der Internetprovider betreiben.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1464_0.png)

Geben Sie dazu die URL für den FTP-Zugriff (z. B. ftp://www.doko-buch.de/) sowie Ihre Credentials (Benutzername, Passwort) ein und klicken Sie die **List-Schaltfläche**. Nach einer gewissen Verzögerung erscheinen in der **ListBox** alle Dateien und Verzeichnisse. Klicken Sie auf ein Verzeichnis, so ändert sich die URL und nach nochmaligem Klick auf die **List**-Schaltfläche erscheint der Verzeichnisinhalt.

Wählen Sie eine Datei aus und klicken Sie die **Download**-Schaltfläche. Die URL wird automatisch vervollständigt und ein Dateidialog **Speichern unter** fordert Sie zur Eingabe des Zielverzeichnisses auf. Die Statusleiste informiert Sie über den erfolgreichen Abschluss der Aktion bzw. über aufgetretene Fehler.

Analog gehen Sie beim Hochladen bzw. Löschen einer Datei vor. Achten Sie bei jeder Aktion auf die korrekte URL und korrigieren Sie diese gegebenenfalls!

Wenn Sie z.B. die Datei **Bild8.jpg** gelöscht haben und Sie sich anschließend über die **List**-Schaltfläche vom Erfolg der Aktion überzeugen wollen, müssen Sie natürlich vorher die URL korrigieren (ftp://www.doko-buch.de/ anstatt ftp://www.doko-buch.de/Bild8.jpg).

## Bemerkungen

- Der hier beschriebene FTP Client stellt lediglich minimale Funktionalitäten (**ListDirectory**, **DownloadFile**, **UploadFile**, **DeleteFile**) bereit. Hauptanliegen ist die Demonstration der wichtigsten FTP-Klassen. Nicht gezeigt, aber vom Prinzip her genauso zu implementieren, sind die Funktionalitäten **AppendFile**, **MakeDirectory**, **ListDirectoryDetails**, **RemoveDirectory** und **Rename**.

- Für einen komfortableren FTP Client wird der Ersatz der **ListBox** durch ein komplexeres Steuerelement (z.B. **ListView**) nebst Einbau von Drag & Drop-Funktionalität empfohlen.

## R497 Lösen von linearen Gleichungssystemen

Das Lösen von **Linearen Gleichungssystemen** gehört mit zur mathematischen Grundlagenausbildung und ist darüber hinaus ein wichtiges Teilgebiet der Numerischen Mathematik. Allerdings dient dieses Thema hier nur als Mittel zum Zweck, denn Hauptanliegen dieses Beitrags ist die Entwicklung eines benutzerdefinierten Steuerelements, welches ein Array (ein- oder zweidimensional) aus **TextBox**-Controls kapselt und von der **UserControl**-Klasse abgeleitet wird.

> **HINWEIS**: Das Erben von der Basisklasse **UserControl** ist immer dann besonders vorteilhaft, wenn die Funktionalitäten mehrerer Windows Forms-Steuerelemente in einer einzigen wiederverwendbaren Einheit kombiniert werden sollen.

1 Wenn Sie nicht von der **UserControl**- sondern von der **Control**-Klasse erben, müssten Sie die gesamte Funktionalität von Grund auf neu erstellen!

## Ein wenig Theorie

Auch heute gibt es noch keine einfachere und bessere Methode zum Lösen linearer Gleichungssysteme als den "guten alten" Gauss-Algorithmus.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1466_0.png)

Wie Sie am obigen Programmablaufplan (PAP) erkennen, lässt sich das Verfahren in zwei Hauptzyklen unterteilen:

- Elimination
- Rücksubstitution

Aufgrund seiner drei ineinander verschachtelten Schleifen verbraucht der Eliminationszyklus die meiste Rechenzeit. Schritt für Schritt wird eine Unbekannte nach der anderen eliminiert, bis schließlich das Gleichungssystem auf eine Restmatrix der Ordnung 1 "zusammengeschrumpft" ist und der Wert für x1 ermittelt werden kann.

Die anschließende Rücksubstitution nutzt die bereits berechneten x-Werte, um sie schrittweise in das nächste höhere Gleichungssystem einzusetzen, aus welchem sich dann ein weiteres x ermitteln lässt. Dabei wird die rechte Seite des GLS mit den gefundenen x-Werten überschrieben, sodass für die Lösung kein extra Speicherplatz erforderlich ist.

> HINWEIS: Kritik ist die Division durch das Hauptdiagonalelement des Gleichungssystems. A(k,k) darf nicht null sein, da sonst der Algorithmus (und mit ihm das Programm) unweigerlich "abstürzt". Um ein solches Debakel zu vermeiden, sollten Sie zu Beginn die Eingabereihenfolge der Gleichungen so umordnen, dass alle Hauptdiagonalelemente einen Wert ungleich null besitzen.

## Komponente CTBMatrix

Öffnen Sie ein neues Projekt als normale Windows Forms-Anwendung und wählen Sie den Menüpunkt Projekt|Benutzersteuerelement hinzufügen.... Vergeben Sie einen aussagekräftigeren Namen als das standardmäßige UserControl1, z.B. CTBMatrix.

```
public partial class CTBMatrix : UserControl // !!!
{
    Die Anzahl der Zeilen und Spalten der Matrix als Zustandsvariablen:
    private int zmax, smax;
    Dem Konstruktor werden die folgenden Parameter übergeben:
    x0,y0 = linke obere Ecke der Matrix,
    b, h = Breite und Höhe einer einzelnen TextBox,
    zmax = Anzahl der Zeilen und Spalten der Matrix.
    public CTBMatrix(int x0, int y0, int b, int h, int zm, int sm)
    {
        int count = 0;
        zmax = zm; smax = sm;    // Zähler zum Durchnummerieren
        for (int z = 0; z < zmax; z++)
        for (int s = 0; s < smax; s++)
        {
            TextBox tb = new TextBox();
            tb.Bounds = new Rectangle(new Point(x0 + s * b, y0 + z * h), new Size(b, h));
            tb.Font = new Font("Arial", 8);
            tb.TextAlign = HorizontalAlignment.Center;
            count += 1;
            tb.Name = "TextBox" + count.ToString();
            tb.Text = tb.Name;
            this.Controls.Add(tb);
        }

        Dem Size-Objekt wird hier die rechte untere Ecke der Komponente übergeben:
        this.Size = new System.Drawing.Size(x0 + smax * b, y0 + zmax * h);
        this.Name = "CTBMatrix";
    }

    Der zweidimensionale Zugriff (wie es sich gehört über einen Indexer):
    public double this[int z, int s]
    {
        get
        {
            int n = (z-1) * smax + s;
            TextBox tb = (TextBox) this.Controls[n-1];
            return Convert.ToDouble(tb.Text);
        }
        set
        {
            int n = (z-1) * smax + s;
            TextBox tb = (TextBox) this.Controls[n-1];
            tb.Text = value.ToString();
        }
    }

    Die Überladung des Indexers für den eindimensionalen Zugriff:
    public double this[int z]
    {
        get
        {
            TextBox tb = (TextBox) this.Controls[z-1];
            return Convert.ToDouble(tb.Text);
        }
        set
        {
            TextBox tb = (TextBox) this.Controls[z-1];
            tb.Text = value.ToString();
        }
    }
}
```
