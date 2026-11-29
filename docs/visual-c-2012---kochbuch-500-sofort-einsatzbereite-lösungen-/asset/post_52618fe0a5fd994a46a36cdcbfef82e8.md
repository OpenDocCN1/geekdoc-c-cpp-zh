
Die Beschreibung der Datenreihe wird über die Name-Eigenschaft bestimmt.

Da wir zwei Datenreihen anzeigen wollen, müssen wir im obigen Editor noch eine weitere Datenreihe einfügen und entsprechend konfigurieren.

## Quelltext

Leider aktualisiert das Chart-Control nicht automatisch die Anzeige und so bleibt uns nichts anderes übrig, als eine "umfangreichere" Ereignisbehandlung für die BindingSource zu realisieren:

```csharp
private void dataSet1BindingSource_ListChanged(object sender, ListChangedEventArgs e)
{
    chart1.DataBind();
}
```

Das obige Ereignis wird bei jeder Datenänderung im DataSet ausgelöst.

## Test

Nach dem Start können Sie einige Werte in das DataGridView eingeben und sich das Ergebnis anzeigen lassen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_294_0.png)

## Bemerkung

Ein Diagramm auf dem Bildschirm sieht ja recht schön aus, doch in vielen Fällen soll das Ergebnis auch zu Papier gebracht werden. Das ist kein Problem, über die Printing-Eigenschaft des Chart-Controls werden alle Aktivitäten rund um die Druckausgabe gebündelt.

Folgende Methoden stehen zur Verfügung:

| Methode | Beschreibung |
| :--- | :--- |
| PageSetup | ... zeigt den bekannten Page Setup-Dialog an. |
| Print | ... druckt das vorliegende Diagramm. Übergeben Sie als Parameter true, wird der bekannte Druckdialog zur Druckerauswahl angezeigt. |
| PrintPaint | Ausgabe des Diagramms auf einem Graphics-Objekt. |
| PrintPreview | Statt der direkten Druckauswahl wird eine Druckvorschau angezeigt. |

BEISPIEL: Eine einfache Druckvorschau ist mit

```csharp
chart1.Printing.PrintPreview();
```

realisierbar.

## R96 WPF-Komponenten mit dem ElementHost anzeigen

Wozu WPF in einem Kapitel über Windows Forms? Die Antwort ist schnell gegeben, wenn die Migration nach WPF ansteht, oder wenn Sie Effekte realisieren wollen, die sich mit den konventionellen Windows Forms-Controls nicht umsetzen lassen.

In unserer kleinen Demo soll eine WPF-Uhr in einen Windows Forms-Formular eingefügt werden. Sicher nichts Spektakuläres, aber hier geht es um ein einfaches Beispiel.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_295_0.png)

### Oberfläche (WPF-Control)

In einem ersten Schritt erstellen Sie zunächst eine ganz gewöhnliche Windows Forms-Anwendung. Entgegen der sonstigen Vorgehensweise wenden wir uns noch nicht Form1 zu, sondern fügen dem Projekt ein neues WPF-Benutzersteuerelement hinzu (siehe folgende Abbildung):

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_296_0.png)

Nachfolgend öffnet sich dieses in der Entwurfsansicht:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_296_1.png)

Im oberen Teil des Designers sehen Sie den grafischen Editor, im unteren Teil den XAML-Editor, dem wir uns nachfolgend zuwenden wollen.

> HINWEIS: Im Unterschied zu den Windows Forms werden die Oberflächen in WPF sprachneutral mittels XAML-Code beschrieben, weitere Details zu dieser recht umfangreichen Thematik finden Sie in unserem Buch [Visual C# 2012 – Grundlagen und Profiwissen].

Erweitern Sie den bereits im Editor vorhandenen Code um die im Folgenden fett gedruckten XAML-Anweisungen:

```xaml
<UserControl x:Class="ElementHost_Bsp.UserControl1"
    ...
    d:DesignHeight="300" d:DesignWidth="300">
    <Canvas Width="300" Height="300">
        <Image Source="uhr.png" Width="300" Height="300" />
        <Line X1="150" Y1="25" X2="150" Y2="150" Width="300" Stroke="Black"
            Height="300">
            <Line.RenderTransform>
                <RotateTransform x:Name="sec" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
        <Line X1="150" Y1="30" X2="150" Y2="150" Width="300" Stroke="Black" Height="300"
            StrokeThickness="7">
            <Line.RenderTransform>
                <RotateTransform x:Name="min" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
        <Line X1="150" Y1="60" X2="150" Y2="150" Width="300" Stroke="Black"
            Height="300" StrokeThickness="7">
            <Line.RenderTransform>
                <RotateTransform x:Name="hour" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
    </Canvas>
</UserControl>
```

An dieser Stelle nur soviel zum Code: Aufbauend auf einem Layout-Element (<Canvas>) fügen wir ein Image sowie drei Line-Elemente hinzu. Letztere verfügen über eine RotTransformation, die wir zur Laufzeit anpassen wollen.

Der Code für unser WPF-UserControl:

```csharp
...
using System.Windows.Threading;
using System.ComponentModel;
...

public partial class UserControl1 : UserControl
{
}
```

Einen Timer instanzieren:

```csharp
System.Timers.Timer timer = new System.Timers.Timer(1000);
```

Die Drehwinkel der Zeiger festlegen:

```csharp
public UserControl1()
{
    InitializeComponent();
    sec.Angle = DateTime.Now.Second * 6;
    min.Angle = DateTime.Now.Minute * 6;
    hour.Angle = (DateTime.Now.Hour * 30) + (DateTime.Now.Minute * 0.5);
}
```

Wenn wir uns im Laufzeitmode befinden, wird der Timer gestartet:

```csharp
if (LicenseManager.UsageMode != LicenseUsageMode.Designtime)
{
    timer.Elapsed += timer_Elapsed;
    timer.Enabled = true;
}
```

Hier aktualisieren wir die Uhrzeit:

```csharp
void timer_Elapsed(object sender, System.Timers.ElapsedEventArgs e)
{
    this.Dispatcher.Invoke(Action(() =>
    {
        sec.Angle = DateTime.Now.Second * 6;
        min.Angle = DateTime.Now.Minute * 6;
        hour.Angle = (DateTime.Now.Hour * 30) + (DateTime.Now.Minute * 0.5);
    }));
}
}
```

Schließen Sie nachfolgend das WPF-Benutzersteuerelement und kompilieren Sie die Anwendung, dies stellt sicher, dass Sie im nächsten Schritt auch Zugriff auf das Control haben.

### Oberfläche (Windows Forms)

Öffnen Sie nun Form1 und fügen Sie dem Formular ein ElementHost-Control hinzu. Über das Aufgabenmenü des Controls können Sie jetzt bequem das gewünschte WPF-Benutzersteuerelement, das wir gerade entworfen haben, hinzufügen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_299_0.png)

Passen Sie nachfolgend noch die Größe des ElementHost-Controls an Ihre Wünsche an, die Größe der jetzt enthaltenen WPF-ComboBox wird dadurch direkt beeinflusst.

Damit ist der Entwurf abgeschlossen und Sie können das Programm wie gewohnt starten. Die WPF-Uhr befindet sich jetzt im Laufzeitmodus und wird automatisch gestartet.

## R97 Die Einstellungen des User-Interface sichern

Manchmal kommt der Wunsch auf, dass nach Neustart einer Anwendung (bzw. nach Schließen und Öffnen eines Formulars) die Benutzerschnittstelle wieder die gleichen Einstellungen aufweisen soll, wie beim letztmaligen Verlassen.

Das vorliegende Rezept beschreibt am Beispiel einer einfachen Eingabemaske, wie Sie die Einstellungen der Steuerelemente in der Konfigurationsdatei speichern können.

### Oberfläche

Öffnen Sie eine neue Windows Forms-Anwendung und platzieren Sie auf dem Startformular Form1 drei TextBoxen und eine CheckBox. Im Eigenschaftenfenster von textBox1 klicken Sie auf die kleine graue Schaltfläche im Untereintrag (PropertyBinding) von (ApplicationSettings):

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_300_0.png)

Es erscheint der Eingabedialog für die Anwendungseinstellungen von textBox1. Öffnen Sie die Klappbox für die Text-Eigenschaft und klicken Sie unten auf "(Neu...)".

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_300_1.png)

Anwendungseinstellungen werden verwaltet.

Tragen Sie als Namen für diese Anwendungseinstellung "Vorname" ein. Auf einen Standardwert (DefaultValue) verzichten wir, denn bei Programmstart soll die TextBox leer sein:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_301_0.png)

Schließen Sie dieses und das folgende Fenster mittels OK. Wiederholen Sie die beschriebene Vorgehensweise für textBox2, textBox3 und checkBox1. Für checkBox1 nehmen Sie allerdings nicht die Text- sondern die Checked-Eigenschaft. Scope können Sie auf User (Benutzerbereich) belassen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_301_1.png)

### Quellcode

Damit die Anwendungseinstellungen beim Schließen des Formulars automatisch gesichert werden, lassen Sie sich zunächst über die Ereignisse-Seite des Eigenschaften-Fensters den Rahmencode für das FormClosing-Event generieren:
