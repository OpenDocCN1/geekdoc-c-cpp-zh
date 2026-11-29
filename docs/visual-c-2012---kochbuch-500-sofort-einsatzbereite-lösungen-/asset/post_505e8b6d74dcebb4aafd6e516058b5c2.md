
## ResServer

Starten Sie Visual Studio, erzeugen Sie ein neues Projekt vom Typ Klassenbibliothek und geben Sie ihm den Namen ResServer. Fügen Sie dem Projekt eine Bitmap (hier BeimChef.bmp) hinzu (Menü Projekt|ResServer-Eigenschaften...-Registrierte Ressourcen).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_780_0.png)

**HINWEIS:** Es genügt, wenn Sie die Grafik einfach über die Zwischenablage (Kontextmenü Einfügen der rechten Maustaste) im Bilder-Bereich ablegen. Die Schaltfläche Resource hinzufügen brauchen Sie dazu nicht.

Im Quellcode belassen Sie es bei der standardmäßigen Namensgebung Class1 und fügen lediglich eine Eigenschaft bild1 hinzu, die den Lesezugriff auf die Resource kapseln soll:

```
...
using System.Drawing;
namespace ResServer
{
    public class Class1
    {
        public Image bild1
        {
            get
            {
                return(ResServer.Properties.Resources.BeimChef);
            }
        }
    }
}
```

Wollen Sie das Projekt wie gewohnt über F5 kompilieren, werden Sie eine Fehlermeldung erhalten, da eine DLL (und eine solche entsteht aus dem Projekttyp Klassenbibliothek) keine startbare Anwendung ergibt. Ein Kompilieren ist aber über das Erstellen-Menü möglich (Erstellen|ResServer erstellen). Im Ergebnis werden Sie im ResServer\bin\Debug-Unterverzeichnis die Assembly ResServer.dll entdecken.

## ResClient

Über das Menü Datei|Hinzufügen|Neues Projekt... fügen Sie eine neue Windows Forms-Anwendung mit dem Namen ResClient hinzu. Auf dem Startformular (Form1) platzieren Sie eine PictureBox und einen Button.

Im Projektmappen-Explorer richten Sie einen Verweis auf ResServer ein (Kontextmenü Verweis hinzufügen...):

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_781_0.png)

### Quellcode (ResClient)

```
namespace ResClient
{
    public partial class Form1 : Form
    {
        ...
        private void button1_Click(object sender, EventArgs e)
        {
            ResServer.Class1 obj = new ResServer.Class1();
            if (pictureBox1.Image == null) pictureBox1.Image.Dispose();
            pictureBox1.Image = obj.bild1;
        }
    }
}
```

### Test

Bevor beide Projekte zusammen kompiliert werden (F5), muss die Clientanwendung zum Startprojekt ernannt werden (Als Startprojekt festlegen im Kontextmenü des Projektmappen-Explorers).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_782_0.png)

### Bemerkungen

Beide Projekte können natürlich auch gemeinsam debuggt werden, was eine komfortable Fehlersuche ermöglicht. Überzeugen Sie sich davon, indem Sie Breakpoints setzen oder sich schrittweise mit F11 durch die Komponenten der Anwendung bewegen.

Die Projektmappendatei ResServer.sln verwaltet in unserem Beispiel auch das (erst später hinzugefügte) Clientprojekt ResClient und sollte deshalb umbenannt werden, z.B. in DLL_Entwicklung.sln. Gleiches sollten Sie auch für den Ordner ResServer tun.

Vielleicht sind Sie erstaunt, wenn Sie nach dem Kompilieren die Assembly ResServer.dll nicht nur im bin\Debug-Unterverzeichnis von ResServer, sondern auch im gleichnamigen Verzeichnis von ResClient vorfinden. Das hat seine Ursache darin, dass in ResClient die Lokale Kopie-Eigenschaft des ResServer-Verweises standardmäßig auf True gesetzt ist (Sie öffnen das entsprechende Eigenschaftenfenster Verweiseeigenschaften über das Eigenschaften-Kontextmenü des ResServer-Verweises, siehe Abbildung).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_782_1.png)

Das Eigenschaftenfenster des ResServer-Verweises in der Clientanwendung:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_783_0.png)

> HINWEIS: Die mit einer lokalen Kopie der DLL verbundenen Vorteile (alle Assemblies sind in einem einzigen Verzeichnis) zahlen sich vor allem bei einer Weitergabe der Anwendung aus.

## R254 Eine Windows Form-Anwendung lokalisieren

Visual Studio bietet weit reichende Möglichkeiten zur bequemen Lokalisierung von Anwendungen, mit seinem komfortablen Ressourcen-Editor lassen sich unter anderem Stringressourcen für lokalisierte Texte in Dialogfenstern oder in Fehlermeldungen anlegen. Zur Laufzeit werden dann mit Hilfe der ResourceManager-Klasse die Ressourcen ausgewählt, die zur aktuellen Sprache bzw. Kultur passen.

Das vorliegende Beispiel soll diese Möglichkeit anhand eines einfachen lokalisierten Programms für Altersberechnung demonstrieren.

### Oberfläche Form1

Öffnen Sie eine neue Windows Forms-Anwendung, setzen Sie die Localizable-Eigenschaft von Form1 auf True und gestalten Sie für Language = (Default) und Deutsch sowie für Language = Englisch (USA) die abgebildeten Bedienoberflächen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_784_0.png)

Wählen Sie das Menü **Projekt|Neues Element hinzufügen...** und anschließend **Ressourcendatei**. Geben Sie der Datei den Namen **WinFormStrings.resx** und tragen Sie im sich öffnenden Ressourcen-Editor die folgenden zwei **Name-Wert-Pärchen** ein:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_784_1.png)

Nachdem die Standard-Ressource fertig ist, wählen Sie wieder das Menü **Projekt|Neues Element hinzufügen...** und erstellen die völlig identisch aufgebaute deutsche Ressourcendatei unter dem Namen **WinFormStrings.de-DE.resx**.

Schließlich fügen Sie eine dritte Ressourcendatei **WinFormStrings.en-US.resx** hinzu, deren "Wert"-Spalte der englischen Übersetzung entspricht:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_784_2.png)

### Quellcode Form1

```
using System.Resources;
using System.Globalization;
using System.Threading;
...
public partial class Form1 : Form
{
```

Die folgende Funktion ermittelt das Alter (in Jahren) am aktuellen Datum:

```
private int berechneAlter(DateTime gebTag, DateTime heute)
{
 int alter = heute.Year - gebTag.Year;
 DateTime gth = gebTag.AddYears(alter);
 if (gth > heute) alter--;
 return alter;
}
```

Die Änderung der CurrentUICulture muss immer vor dem Aufruf von InitializeComponent() erfolgen:

```
public Form1()
{
 Thread.CurrentThread.CurrentUICulture = new CultureInfo("en-US");
 //Thread.CurrentThread.CurrentUICulture = new CultureInfo("de-DE");
 InitializeComponent();
}
```

Als "Schaltzentrale" für die Auswahl der richtigen Ressourcen dient eine ResourceManager-Instanz:

```
ResourceManager rm =
 new ResourceManager("Globalisierung2.WinFormStrings", typeof(Form1).Assembly);
```

Der Button zur Berechnung des Alters:

```
private void button1_Click(object sender, EventArgs e)
{
 try
 {
 DateTime dat1 = Convert.ToDateTime(textBox1.Text);
 DateTime dat2 = DateTime.Now;
 }
```

Der Zugriff auf die Text-Ressourcen läuft über die GetString-Methode des ResourceManager:

```
label2.Text = rm.GetString("strMessage2") +
 berechneAlter(dat1, dat2).ToString();
}
catch
{
 MessageBox.Show(rm.GetString("strMessage")); }
}
```

...

### Oberfläche Form2

Mit Form2 realisieren wir die Auswahl des jeweiligen Landeinstellung, fügen Sie eine Combo-Box mit zwei Einträgen (Deutschland, USA) sowie einen Button hinzu

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_786_0.png)

### Quelltext Form2

```
public partial class Form2 : Form
{
```

Je nach Auswahl in der ComboBox setzen wir die Spracheinstellungen für Form1 ein und übergeben diese an den Konstruktor:

```
private void button1_Click(object sender, EventArgs e)
{
 string ci;
```

Hier können Sie weitere Unterscheidungen realisieren:

```
switch (comboBox1.SelectedIndex)
{
 case 1:
 ci = "en-US";
 break;
 default:
 ci = "de-DE";
 break;
}
 Form1 frm = new Form1(ci);
 frm.Show();
}
```

Die Default-Einstellung für unser Projekt festlegen:

```
private void Form2_Load(object sender, EventArgs e)
{
 comboBox1.SelectedIndex = 0;
}
```

### Test

In Abhängigkeit von der eingestellten CurrentUICulture erscheint die deutsche oder die englische Bedienoberfläche und der Antworttext wird der entsprechenden Ressourcendatei entnommen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_787_0.png)

Geben Sie ein ungültiges Datum ein, so erscheint die Fehlermeldung in der richtigen Sprache:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_787_1.png)

> HINWEIS: Der Ressourcen-Editor von Visual Studio ermöglicht nicht nur das Hinzufügen von String-Ressourcen, sondern auch von Bild-, Text- und Audiodateien.

## R255 Eine Assembly dynamisch einbinden

Nicht immer steht schon zur Entwurfszeit fest, welche Klasse/Funktion für eine bestimmte Aufgabe eingesetzt werden soll. Aus der guten alten Win32-Welt kennen Sie bestimmt noch das dynamische Laden von DLLs mittels LoadLibrary. Mit der Funktion GetProcAddress konnten Sie den Zeiger auf eine Funktion ermitteln und dann diese Funktion dynamisch aufrufen.

Das .NET-Framework stellt Ihnen die gleiche, jedoch dank Reflection wesentlich leistungsfähigere Funktionalität zur Verfügung. Von Interesse sind in diesem Zusammenhang
