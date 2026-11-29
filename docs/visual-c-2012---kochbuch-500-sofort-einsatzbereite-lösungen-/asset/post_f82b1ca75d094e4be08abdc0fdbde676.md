
using System.Drawing; // für die Grafikoperationen

Zunächst sind einige globale Variablen hinzuzufügen:

```csharp
private Graphics g = null; // Graphics-Objekt für PaintBox
private byte[] BA = null; // Puffer-Array für die Pegelwerte
private float ymax, // Breite des Diagramms (Pixel)
    y0, // y-Koordinate der Diagramm-Mittellinie (Pixel)
    v; // Streckungsfaktor der Amplitude
private int i = 0; // Zähler für Timer-Ticks ab Start
private DateTime tStart; // Startzeit der Aufnahme
private int msec = 0; // seit Start abgelaufene Zeit in Millisekunden
```

Die Pegelabfrage soll alle 10 ms stattfinden, die Länge des aufzuzeichnenden Diagramms beträgt 1 Minute:

```csharp
private const int iv = 10; // Timer-Intervall (ms)
private const int tmax = 60000; // Länge der Zeitachse (ms)
```

## Initialisieren der globalen Variablen:

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    ...
    g = pictureBox1.CreateGraphics();
    iv = Timer1.Interval; // Voreinstellung 10ms
```

Die erforderliche Größe des Puffer-Arrays ergibt sich aus obigen Konstanten:

```csharp
BA = new Byte[tmax * iv]; // 6000 gespeicherte Werte (ca. 60sek)
```

## Abmessungen des Diagramms:

```csharp
xmax = pictureBox1.Width;
y0 = pictureBox1.Height / 2;
```

Der vom MCI gelieferte Maximalpegel beträgt 127. Da bei Vollaussteuerung der obere bzw. untere Rand der PaintBox nicht ganz erreicht werden soll, bauen wir in den Streckungsfaktor eine kleine Reserve ein:

```csharp
v = y0 / 140;
...
}
```

## Eine Ergänzung im Click-Eventhandler des Buttons:

```csharp
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "START")
    {
        ...
```

Nach dem Klick auf START beginnt eine neue Aufnahme, d.h., die Startzeit wird zugewiesen, der Zähler zurückgesetzt und das alte Diagramm gelöscht:

```csharp
tStart = DateTime.Now;
i = 0;
pictureBox1.Refresh();
}
... 
}
```

Bei einem Timerintervall von 10ms und 6000 Durchläufen ist die Endzeit in der Regel deutlich länger als die erwarteten 60 Sekunden¹. Wollen Sie eine exakte Anzeige der seit Start abgelaufenen Sekunden hinzufügen, so kommen Sie um ein TimeSpan-Objekt nicht herum.

Der Aufbau der Grafik erfolgt synchron mit der Pegelabfrage. Der vorhandene Tick-Eventhandler des Timers ist deshalb wie folgt zu ergänzen:

```csharp
private void timer1_Tick(object sender, EventArgs e)
{
... 
}
```

Die folgende Zeile ist kein Fehler, denn während die Soundaufnahme läuft, hat der Button die Beschriftung STOPP:

```csharp
if (button1.Text == "STOP")
{
TimeSpan ts = new TimeSpan(DateTime.Now.Ticks - tStart.Ticks);
int sec = Convert.ToInt32(ts.TotalSeconds);
}
```

Anzeige der abgelaufenen Zeit (Sekunden):

```csharp
label1.Text = sec.ToString();
```

Abbruchkriterium bei 60sek:

```csharp
if (sec == tmax / 1000)
{
}
```

Speichern am Schluss:

```csharp
saveFile();
button1.Text = "START";
return;
}
```

Um die x-Koordinate exakt berechnen zu können, muss die Auflösung zumindest im Millisekundenbereich liegen:

```csharp
msec = Convert.ToInt32(ts.TotalMilliseconds);
float x = msec * xmax / tmax;
```

## Pegel in Diagramm eintragen:

```csharp
g.DrawLine(new Pen(Color.Red, 0.1F), x, y0 - level * v, x, y0 + level * v);
```

## Abspeichern des Pegels im Puffer-Array:

```csharp
BA[i] = level;
...
}
```

Damit muss nach einem Verdecken des Formulars das Diagramm nicht auf Nimmerwiedersehen verschwinden, muss es im Paint-Eventhandler der PaintBox komplett neu gezeichnet werden:

```csharp
private void pictureBox1_Paint(object sender, PaintEventArgs e)
{
    Graphics g = e.Graphics;
    ...
}
```

Abstand zwischen zwei gespeicherten Werten auf Position i:

```csharp
float dx = xmax / tmax * msec / 1;
```

Der Pufferspeicher wird bis zur Position i ausgelesen und angezeigt:

```csharp
for (int j = 0; j < i; j++)
    g.DrawLine(new Pen(Color.Red, 0.1F), j*dx, y0 - BA[j] * v, j*dx, y0 + BA[j] * v);
}
```

## Test

Jetzt können Sie unmittelbar während der Sound-Aufnahme den kontinuierlichen Pegelverlauf "live" beobachten.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_648_0.png)

Bei STOPP, bzw. nach Ablauf von 60 Sekunden, wird die Datei Test.wav automatisch im Projektverzeichnis abgelegt.

## R201 Sound-und Video-Dateien per MCI abspielen

Für die Wiedergabe von Sound und Videos in Windows Forms-Anwendungen gibt es bereits einige vorgefertigte .NET- oder auch ActiveX-Steuerelemente (SoundPlayer, WindowsMediaPlayer, ...).

Wollen Sie aber individuelle Wünsche realisieren, wie zum Beispiel eine eigene Benutzeroberfläche, oder einfach nur mit verschiedenen Befehlen experimentieren, so können Sie die MCI-Schnittstelle direkt ansprechen. Diese allerdings ist nicht Teil von .NET, sondern gehört zum Urbestand von Windows (seit 3.1), d.h., die Fremdbibliothek `winmm.dll` muss importiert werden.

Mittels einfacher Kommandos (`Open`, `Play`, ...) können Sie dann auf alle verfügbaren Multimedia-Geräte zugreifen, für die ein MCI-Treiber existiert.

Das vorliegende Rezept demonstriert dies anhand eines einfachen "selbstgestrickten" Players für Sound- und Videodateien unterschiedlichster Formate (Wave, MP3, Midi, AVI, WMV, MPEG etc.).

## Oberfläche

Öffnen Sie eine neue Windows Forms-Anwendung und gestalten Sie die Oberfläche von `Form1` mit vier `Buttons`, zwei `TrackBar`s und je einem `Label`, `OpenFileDialog`, `Timer` und `StatusStrip`. Setzen Sie die `TopMost`-Eigenschaft von `Form1` auf `True`.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_649_0.png)

## Klasse C_MCI

Den Zugriff auf die MCI-Schnittstelle kapseln wir in einer separaten Klasse `C_MCI`, die wir über das Menü `Projekt`/`Klasse hinzufügen...` erzeugen:

```csharp
...
using System.IO;
using System.Text;
```

Vergessen Sie nicht, für den (unmanaged) Zugriff auf die Windows-API den folgenden Namespace einzubinden:

```csharp
using System.Runtime.InteropServices;
```

```csharp
namespace MCIPlayer
{
    public class C_MCI
```

```csharp
{

```

Die beiden erforderlichen MCI-Funktionen sind Teil der Datei `winmm.dll`. Dabei definiert der (optionale) `CharSet`-Parameter die automatische Übergabe von Zeichenfolgen (Marshalling) entsprechend des jeweiligen Zielbetriebssystems.

```csharp
[DllImport("winmm.dll", CharSet = CharSet.Auto)]
```

Die Funktion `mciSendString` ist das Herzstück des Programms, sie sendet unsere Befehle an die MCI-Schnittstelle:

```csharp
private static extern int mciSendString(string lpstrCommand,
StringBuilder lpstrReturnString,
int ureturnlength, IntPtr hwndCallback);
```

Die MCI-Funktion `mciGetErrorString` gibt uns Fehlertexte für einen bestimmten Fehlercode zurück:

```csharp
[DllImport("winmm.dll", CharSet = CharSet.Auto)]
private static extern int mciGetErrorString(int dwError,
StringBuilder lpstrBuffer, int ulength);
```

Ein bestimmtes MCI-Gerät wird innerhalb der Befehlszeilenkette über einen frei definierbaren Alias identifiziert:

```csharp
private string alias = "mciAlias";
```

Eine private Zustandsvariable zeigt an, ob das angesprochene MCI-Gerät geöffnet ist:

```csharp
private bool isOpen = false;
```

Der Leszugriff:

```csharp
public bool isOpen
{
 get
 {
 return this.isOpen;
 }
 }
```

Mit der Funktion `getMciError` kapseln wir den Aufruf der API-Funktion `mciGetErrorString` und erhalten damit zum Fehlercode den entsprechenden Fehlertext:

```csharp
public string getMciError(int errCode)
{
 StringBuilder errMsg = new StringBuilder(255);
 if (mciGetErrorString(errCode, errMsg, errMsg.Capacity) == 0)
 return "MCI-Fehler " + errCode;
 else
 return errMsg.ToString();
 }
```

Alles beginnt mit dem Befehl zum Öffnen einer Multimedia-Datei:

```csharp
public void Open(string filename)
{

```

Vorher schließen wir eine eventuell zuvor noch geöffnete Datei:

```csharp
if (this.isOpen) this.Close();
```

Nun wird überprüft, ob die übergebene Multimedia-Datei tatsächlich existiert:

```csharp
if (File.Exists(filename) == false)
{
MessageBox.Show("Die Datei " + filename + " ist nicht vorhanden!", "Fehler",
MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

Jetzt kommen wir zum wichtigsten Parameter, dem MCI-Befehlsstring. Dieser besteht aus einzelnen Kommandos, die durch Leerzeichen voneinander getrennt sind. Da aber auch der Dateipfad Leerzeichen enthalten kann, führt das häufig zu unergründbaren Fehlern. Wir müssen deshalb den Dateinamen in doppelte Anführungszeichen einschließen, also gewissermaßen "String im String" realisieren, dazu müssen die Anführungszeichen durch Voranstellen eines Backslash (`\`) "escapet" werden.

Der komplette MCI-Befehlsstring zum Öffnen einer Datei besteht aus dem Open-Kommando, dem Dateinamen, dem Medientyp und dem Alias:

```csharp
string mciStr = "open \"" + filename + "\" type mpegvideo alias " + this.alias;
```

Nun kann das MCI-Gerät geöffnet werden:

```csharp
int res = mciSendString(mciStr, null, 0, IntPtr.Zero);
```

Zur Fehleranzeige verwenden wir hier einfachheitshalber ein Meldungsfenster, könnten aber stattdessen auch eine eigene Fehlerklasse definieren und eine Ausnahme werfen (throw MCI_Exception):

```csharp
if (res != 0)
{
MessageBox.Show(getMciError(res),
"MCI-Fehler beim Öffnen des Geräts ('Open'-Befehl)",
MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

> HINWEIS: Eine Fehlerbehandlung ähnlich der obigen haben wir bei allen MCI-Aufrufen implementiert, im Folgenden aber aus Platzgründen darauf verzichtet (siehe Buch-Beispieldateien).

Das Zeitformat für Positionsangaben auf Millisekunden festlegen:

```csharp
res = mciSendString("set " + this.alias + " time format ms", null, 0, IntPtr.Zero);
```

Unsere Multimedia-Datei ist geöffnet:

```csharp
this.isOpen = true;
}
```
