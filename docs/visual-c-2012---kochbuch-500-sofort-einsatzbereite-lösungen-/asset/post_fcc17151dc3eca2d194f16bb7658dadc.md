
wird zur Laufzeit durch den Nutzer erzeugt. Temporäre Dateien auf der Festplatte werden wir nicht brauchen.

## Quellcode (User Control)

Erzeugen Sie zunächst ein neues Benutzersteuerelement mit dem Namen _Canvas.ascx_.

```csharp
using System.ComponentModel;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Drawing.Imaging;

public partial class Canvas : System.Web.UI.UserControl
{
    private Bitmap myBW;
}
```

Unsere Schnittstelle nach außen (Eigenschaft _Bitmap_):

```csharp
public Bitmap Bitmap
{
    get
    {
        return (Bitmap) Session[String.Concat(this.UniqueID, "_Bitmap")];
    }
    set
    {
        Session[String.Concat(this.UniqueID, "_Bitmap")] = value;
    }
}
```

> **HINWEIS:** Wenn die obigen Aufrufe "böhmisch" vorkommen: wir speichern die übergebene Bitmap in einer _Session_-Variablen und rufen Sie auch von dort wieder ab.

Wer jetzt vielleicht vermutet hat, dass wir _Form_Load für die Grafikausgabe nutzen, liegt falsch. Sie könnten hier zwar eine Grafikausgabe realisieren, von ihrer umgebenden HTML-Seite würde jedoch nichts übrig bleiben. Die Gründe: Das Ereignis tritt zu zeitig auf (noch vor dem Rendern der HTML-Seite), und es wird ausschließlich eine Grafik (_Response.End_) zurückgegeben.

Deshalb überschreiben wir die _Render_-Methode des Controls:

```csharp
protected override void Render(HtmlTextWriter output)
{
```

Wir ermitteln den URL der umgebenden Seite

```csharp
string myurl = Request.Url.ToString();
```

und basteln uns daraus einen Querystring:

```csharp
myurl = String.Concat(myurl, "?", this.UniqueID, "=1").Replace(".", "%2E");
```

> **HINWEIS:** Die Eigenschaft _this.UniqueID_ gibt den eindeutigen Bezeichner des Controls zurück!

Die einzige Ausgabe unseres Controls bleibt zunächst die folgende Zeile:

```csharp
output.Write("<img id='0' src='1'>", this.UniqueID, myurl);
```

Das Control erzeugt lediglich einen img-Tag, was zunächst nicht sonderlich interessant ist, wesentlich wichtiger ist die Quelle der Grafik: Es handelt sich um die aufrufende Seite mit einem zusätzlichen Querystring, den wir im Weiteren auswerten wollen.

Dazu nutzen wir die OnInit-Methode des neuen Controls, die wir überschreiben müssen:

```csharp
protected override void OnInit(EventArgs e)
{

```

Stimmt der Querystring mit der aktuellen Controlinstanz überein?

```csharp
if (Request.Params[UniqueID] == null)
{

```

Wir prüfen zunächst, ob es schon eine Grafik gibt. Um unschöne Effekte zu vermeiden, liefern wir im Zweifelsfall eine Mini-Grafik (1x1 Pixel) zurück:

```csharp
if ((Session[String.Concat(this.UniqueID, "_Bitmap")] == null)
{
    myBMP = (Bitmap)Session[String.Concat(this.UniqueID, "_Bitmap")];
}
else
{
    myBMP = new Bitmap(1, 1);
}
Response.Clear();
```

Konvertieren in GIF und Zurückschreiben an den Client:

```csharp
Response.ContentType = "image/gif";
myBMP.Save(Response.OutputStream, ImageFormat.Gif);
Response.End();
}
}
```

HINWEIS: Sie könnten statt der Bitmap auch die GIF-Grafik auf dem Server speichern (Session), diese ist kleiner als die Bitmap. Sie müssen dann aber auf eine sonst mögliche Nachbearbeitung der Grafik verzichten.

## Quelltext (Default.aspx)

Ziehen Sie einfach unser neues Canvas-Control aus dem Projektmappen-Explorer in die Arbeitsfläche. Mit dem Klick auf einen Button werden wir die Bitmap wie in einem normalen Windows Forms-Programm erzeugen:

```csharp
...
public partial class _Default : System.Web.UI.Page
{
protected void Button_Click(object sender, EventArgs e)
{

```

Zunächst erzeugen wir eine Bitmap in der gewünschten Größe:

```csharp
Bitmap img = new Bitmap(400, 400);
```

Ein Graphics-Objekt für die Bitmap:

```csharp
Graphics g = Graphics.FromImage(img);
```

Den Hintergrund füllen (sonst schwarz):

```csharp
g.FillRectangle(new SolidBrush(Color.White), new Rectangle(0, 0, 400, 400));
```

Als Beispiel geben wir etwas Text aus:

```csharp
string s = "Gedrehter Text ...";
Font f;
g.TranslateTransform(img.Width / 2, img.Height / 2);
for (int i = 1; i < 25; i++)
{
    f = new Font("Arial", i);
    g.DrawString(s, f, Brushes.Black, i + 10, 0, StringFormat.GenericTypographic);
    g.RotateTransform(18);
}
Canvas1.Bitmap = img;
```

## Test

Starten Sie das Programm und klicken Sie auf den Button:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1355_0.png)

Mit etwas Phantasie fallen Ihnen sicher noch eine Menge von Anwendungsmöglichkeiten für das neue User Control ein.

## R474 Die Upload-Begrenzung ändern

Per Default-Einstellung sind Uploads (z.B. mittels FileUpload-Komponente) aus Sicherheitsgründen auf eine Größe von vier Megabyte beschränkt. Wollen Sie diese Beschränkung aufgeben, müssen Sie die Web.Config ändern.

### BEISPIEL: Upload-Beschränkung auf 16 MByte erhöhen

```xml
<configuration>
  <appSettings>
  <connectionStrings/>
  <system.web>
    <httpRuntime maxRequestLength="16384"/>
  ...
```

## R475 Eine Webseite per JavaScript drucken

Möchten Sie auf Ihrer ASP.NET-Seite auch die Möglichkeit anbieten, diese zu drucken? Kein Problem, mit einer einzigen Zeile JavaScript-Code lässt sich dieser Wunsch erfüllen.

### Oberfläche

Fügen Sie dem Web Form einen Button hinzu und definieren Sie dessen OnClientClick-Eigenschaft mit

```javascript
javascript:window.print();
```

### Test

Nach Klick auf den Button blendet der Browser automatisch den Druckdialog ein, Sie brauchen nur noch den gewünschten Druck auszuwählen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1357_0.png)

## R476 Ein Projekt auf den IIS exportieren

Nachdem unsere Anwendung nun schon ganz gut funktioniert, wollen wir den letzten Schritt wagen, die Veröffentlichung auf einen richtigen Web-Server.

Zur Erinnerung: Bisher haben wir nur mit dem Test-Server von Visual Studio gearbeitet, der schon von einem zweiten PC aus nicht mehr erreichbar ist.

Für den Export unserer Web-Anwendung bietet Visual Studio ein eigenes Tool, das Sie über den Menüpunkt Website/WebSite kopieren erreichen¹.

¹ Vorausgesetzt, Sie haben ein ASP.NET-Website-Projekt erstellt.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1358_0.png)

Klicken Sie im Toolbar den Button *Verbinden* und wählen Sie die Zugangsart zu Ihrem Webserver. Wir belassen es beim Export unseres Webs bei einem lokal laufenden IIS und erzeugen dort eine neue Webanwendung:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1358_1.png)

Nach dem Kopieren können Sie den Internet Explorer aufrufen und den Zugriff auf die Webanwendung testen.

## R477 Ärger mit den Cookies vermeiden

Sollten Sie, was gar nicht so abwegig ist, mit folgender Fehlermeldung konfrontiert werden,

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1359_0.png)

haben Sie entweder einen Tippfehler in Ihrem Beispiel oder Ihr Browser/Firewall blockt Cookies ab.

Die Ursache: Eine Session erfordert einen eindeutigen Bezeichner auf dem Client, der im Standardfall per Cookie realisiert wird. Ist das Erzeugen von Cookies auf dem Client nicht möglich (Ursache siehe oben), können im zweiten Formular nicht mehr die Daten aus dem Session-Objekt ausgelesen werden, für den Server fehlt einfach der Zusammenhang.

Für diesen Fall haben sich die MS-Programmierer einen Trick einfallen lassen. Statt lokaler Cookies wird ein virtuelles Verzeichnis (die Session-ID) in den URL eingefügt, dessen Name bei relativ miteinander verlinkten Seiten durch den Browser automatisch immer wieder eingefügt wird.

Bevor dieser Mechanismus greift, müssen Sie jedoch in der Web.config eine Änderung vornehmen. Fügen Sie bitte folgenden Abschnitt ein:

```xml
<configuration>
<appSettings/>
<system.web>
<compilation debug="true"/>
<sessionState mode="InProc" cookieless="true" timeout="20"/>
```

Wichtig ist der Wert des Attributes cookieless. Speichern Sie die Datei Web.config ab, um die Änderungen für den Server zu übernehmen.

Bei einem erneuten Start Ihrer Anwendung sollte die Adresszeile für Default.aspx wie folgt aussehen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1359_1.png)

Beachten Sie die in Klammern gespeicherte Session-ID. Beim Aufruf von *Details.aspx* ist der Browser dafür verantwortlich, die Adresse entsprechend zu erweitern. Dies erfolgt automatisch, da wir nur eine relative Pfadangabe für *Details.aspx* angegeben hatten.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1360_0.png)

Damit wäre auch das kleine Problem mit den Cookies bzw. der Session-ID gelöst.

## R478 Einen XML-Webdienst programmieren

Zu den herausragenden Features der .NET-Technologie gehören auch die Webdienste (Web Services).

Wir wollen in diesem Rezept die Windows Forms-Applikation aus R362 in eine verteilte Web-Anwendung umwandeln. Dazu entwerfen wir zunächst einen Webservice, der geeignete Methoden zum Analysieren der Festplatte bereitstellt (*GetDirectories*, *GetFiles*), sowie einige erste rudimentäre Bearbeitungsfunktionen vorhält (*DeleteFile*, *UploadFile*, *DownloadFile*).

Zum Testen benötigen Sie den Webdienst-Client aus dem Rezept

- R479 Einen Webdienst-Client erstellen

### Projekt vorbereiten

Nach dem Start von Visual Studio wählen Sie die Option *Datei/Neu/WebSite* und anschließend die Projektvorlage *ASP.NET Webdienst*. Belassen Sie es auch bei diesem Beispiel bei der Default-Einstellung "Location=Dateisystem" und warten Sie, bis das Projekt eingerichtet ist.

Löschen Sie im Anschluss die bereits automatisch erzeugten *Service.asmx* und *Service.cs* und erstellen Sie einen neuen Webdienst mit dem Namen *FileCommander.asmx*.

### Quellcode

Wir wechseln in *FileCommander.cs* und führen am vorhandenen Code-Skelett die folgenden Änderungen durch:

```csharp
using System.Web.Services;
using System.Web.Services.Protocols;
using System.IO;

[WebService(Namespace = "http://tempuri.org/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
```
