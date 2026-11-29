
Nun kann der Dateizugriff erfolgen:

```csharp
FileStream rStream = new FileStream(pfad, FileMode.OpenOrCreate, FileAccess.Read);
BinaryFormatter binReader = new BinaryFormatter();
```

Die folgende Abfrage schließt eine neue erzeugte, also leere, Datei aus:

```csharp
if (rStream.Length > 0)
```

Alle Datensätze durchlaufen:

```csharp
for (int i = 0; i < pmax; i++)
```

Jedes Objekt wird aus der Datei gelesen, deserialisiert und im Array abgespeichert:

```csharp
pliste[i] = (CPerson)binReader.Deserialize(rStream);
rStream.Close();
return pliste;
}
```

Das Pendant zur readFile-Methode ist die writeFile-Methode:

```csharp
public static void writeFile(Person[] pliste)
{
    int pmax = pliste.Length;
    FileStream wStream = new FileStream(pfad, FileMode.OpenOrCreate, FileAccess.Write);
    BinaryFormatter binWriter = new BinaryFormatter();
```

Alle Datensätze des Arrays durchlaufen:

```csharp
for (int i = 0; i < pmax; i++)
```

Objekt serialisieren und in Datei schreiben:

```csharp
binWriter.Serialize(wStream, pliste[i]);
wStream.Close();
}
}
```

> HINWEIS: Wenn pmax vergrößert wird, muss vorher die alte Datei gelöscht werden!

## Die Verwaltung des Pattern

Fast haben wir es geschafft. Was noch fehlt ist die "Verdrahtung" des Observer-Pattern, d.h., die Registrierung der Observer beim Subjekt. Welche Eventhandler welcher Klasse sollen mit welchem Ereignis welcher Klasse verbunden werden?

Außerdem müssen die am Observer-Pattern beteiligten Klassen `Form1` und `CDateien` noch instanziiert werden. All diese Verwaltungsaufgaben verlagert man am besten in eine separate Klasse, die den Nachrichtenaustausch koordiniert, wir nehmen dazu ein Formular `MainForm`, welches mit zwei CheckBox-Komponenten und einer Schaltfläche ausgestattet ist (siehe folgende Abbildung).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1508_0.png)

Die zweite CheckBox berichtet den Anschluss eines zweiten Observers vor, den wir aber aus Platzgründen hier nicht beschreiben können (siehe Beispieldaten zum Buch).

```csharp
public partial class MainForm : Form
{
    private const int omax = 100;
    private CDateien personen = null;
    private Form1 UI_1 = null;
```

Im Konstruktor des Formulars kümmern wir uns um das Erzeugen der an unserem Observer-Pattern beteiligten Objekte:

```csharp
public MainForm()
{
    InitializeComponent();
```

Datenklasse instanzieren und initialisieren:

```csharp
personen = new CDateien();
```

Datei einlesen bzw. neue leere erzeugen:

```csharp
personen.DatenListe = CPersistenz.readFile(omax);
```

Observer erzeugen:

```csharp
UI_1 = new Form1();
    UI_1.Show();
}
```

Der Observer wird "verdrahtet":

```csharp
private void checkBox1_CheckedChanged(object sender, EventArgs e)
{
    if (checkBox1.Checked)
    {
```

Verbindung zwischen UI und Daten herstellen:

```csharp
personen.Person_Changed += UI_1.UpdateUI;
UI_1.BtnClicked += personen.UpdateData;
```

Den ersten Datensatz anzeigen:

```csharp
UI_1.Init();
    }
    else
    {
```

Verbindung zwischen UI und Daten lösen:

```csharp
personen.Person_Changed -= UI_1.UpdateUI;
UI_1.BtnClicked -= personen.UpdateData;
    }
}
```

Das Programm beenden:

```csharp
private void button2_Click(object sender, EventArgs e)
{
    this.Close();
}
```

Anstatt eines umständlichen Dateidialogs “Datei speichern”, taucht beim Schließen des Formulars lediglich ein Meldungsfenster auf:

```csharp
private void MainForm_FormClosing(object sender, FormClosingEventArgs e)
{
    if (MessageBox.Show("Änderungen in Datei speichern?",
        "Datei speichern", MessageBoxButtons.YesNo,
        MessageBoxIcon.Question) == DialogResult.Yes)
```

Datenliste in Dateien schreiben:

```csharp
CPersistenz.writeFile(personen.DatenListe);
}
```

Damit dieses Formular zum Startformular der Anwendung wird, müssen Sie die Datei `Program.cs` (siehe Projektmappen-Explorer) öffnen und die im folgenden Code fettgedruckte Änderung vornehmen.

```csharp
[STAThread]
static void Main()
{
    Application.EnableVisualStyles();
    Application.SetCompatibleTextRenderingDefault(false);
    Application.Run(new MainForm());
}
```

## Test und Diskussion

Wenn Sie das Programm erstmalig in Betrieb nehmen, wird automatisch eine neue, leere Datei angelegt.

Nach jedem Neustart des Programms müssen Sie zunächst den gewünschten Observer anmelden. Erst dann können Sie durch die Datensätze blättern, editieren oder neue Werte eingeben, anderenfalls werden im Observer keine Daten angezeigt.

HINWEIS: Das Abspeichern der vorgenommenen Änderungen erfolgt bei dieser Observer-Variante erst nach dem Weiterblättern!

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1510_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1510_1.png)

Wenn Sie zum Beispiel vorwärts blättern, wird im standardmäßigen Eventhandler des Buttons keine Verarbeitung vorgenommen, sondern eine Ereigniskette (quasi ein Methoden-Callback) in Gang gesetzt:

- 1. Es wird das benutzerdefinierte `OnClicked`-Ereignis ausgelöst. Dieses Ereignis transportiert den im UI aktuell dargestellten Datensatz.
- 2. Da die Klasse `CData` das `OnClicked`-Ereignis abonniert hat, wird es dort im `UpdateData`-Eventhandler ausgewertet. Das mit dem Ereignis übergebene `CPerson`-Objekt wird abgespeichert, der Datensatzzeiger wird inkrementiert und das benutzerdefinierte Ereignis `Person_Changed` wird ausgelöst, mit ihm wird das nächste `CPerson`-Objekt übergeben.
- 3. Da das `Person_Changed`-Ereignis von der Klasse `Form1` abonniert wurde, wird es dort im `UpdateUI`-Eventhandler verarbeitet, d.h., das übergebene `CPerson`-Objekt wird im UI angezeigt.

Noch einmal in Kürze: Anstatt in den von der IDE standardmäßig generierten Eventhandler für die UI-Controls (Schaltflächen etc.) Informationen zu verarbeiten, wie zum Beispiel Methoden von Objekten aufzurufen, werden nacheinander zwei benutzerdefinierte Ereignisse ausgelöst und verarbeitet.

Eine ganze Menge Aufwand für eine simple Dateiverwaltung mit Eingabemaske, nicht wahr? Ok, für unser einfaches Beispiel lohnt sich das kaum. Aber völlig anders sieht es aus, wenn sich nicht nur ein, sondern mehrere Observer beim Subjekt registriert haben.

## Ein zweiter Observer

Die folgende Abbildung zeigt unser Beispiel mit einem zweiten Observer. Dieser besitzt eine erweiterte Funktionalität, auch das Abspeichern geschieht diesmal nicht automatisch beim Weiterblättern, sondern nur beim Klicken der "Speichern"-Schaltfläche.

Laden Sie sich dieses Beispiel aus den Buchdaten und experimentieren Sie! Egal mit welcher der beiden Benutzerschnittstellen Sie arbeiten, wie von Geisterhand werden die Änderungen sofort im anderen UI sichtbar, vorausgesetzt es ist angemeldet.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1511_0.png)

Würden Sie das Problem mehrerer Observer auf traditionelle Weise lösen wollen, würde Ihr Programm mit wachsender Anzahl von Observern mehr und mehr im Chaos versinken. Wer das nicht glaubt, soll es bitte selbst einmal ausprobieren! Denkbar wäre z.B. ein weiterer Observer, der zur Anzeige ein Tabellen-Control (z.B. `DataGridView`) verwendet.

## Zusammenfassung

Zur Implementierung eines Microsoft Event-Pattern sind folgende Schritte erforderlich:

- 1. Definition eines Delegaten, der den Ereignistyp beschreibt. Dieser entspricht der Signatur der Eventhandler, die Parameter sind `sender` und `e`.
- 2. Definition einer von `EventArgs` abgeleiteten Klasse, welche die vom Ereignis zu übergebenden Informationen beschreibt.
- 3. Auslösen des Ereignisses im Subjekt innerhalb einer `On...`-Methode. Dabei werden eine Referenz auf die Subjekt-Klasse (`sender`) und eine Instanz der von `EventArgs` abgeleiteten Klasse (`e`) mit übergeben.
- 4. Definition eines `Update`-Eventhandlers für dieses Ereignis im Observer.
- 5. Verbinden des Observers mit dem Subjekt, d.h., Verbinden des Ereignisses mit dem Eventhandler. Diese Verbindung kann jederzeit wieder gelöst werden (Registrieren/Deregistrieren).

Dank Multicast-Events dürfen sich mehrere Observer (bzw. deren Eventhandler) bei einem bestimmten Ereignis des Subjekts registrieren. Es sind nur geringe Code-Ergänzungen erforderlich, um weitere Ereignisse zu beliebigen Objekten (Subjekten) hinzuzufügen und diese in beliebigen anderen Objekten (Observern) zu behandeln.

In unserem Beispiel sind die Klassen `Form1` (bzw. `Form2`) und `CDaten` sowohl Subjekt als auch Observer.

Charakteristisch für das Observer-Pattern ist die lose Kopplung der Objekte, die jederzeit leicht wieder aufgelöst werden kann. Damit ist den gefürchteten zirkulären Referenzen der Nährboden entzogen, denn die miteinander interagierenden Objekte instanzieren sich nicht gegenseitig, sondern "belauschen" sich nur und reagieren entsprechend, die klassischen Methoden-Callbacks sind überflüssig geworden.

Mit wachsender Projektgröße macht sich der Mehraufwand an Schreibarbeit schnell bezahlt, als Lohn der Mühe winken Stabilität, Übersichtlichkeit und Erweiterbarkeit sowie das tolle Gefühl, auf den Höhen der OOP zu wandeln.
