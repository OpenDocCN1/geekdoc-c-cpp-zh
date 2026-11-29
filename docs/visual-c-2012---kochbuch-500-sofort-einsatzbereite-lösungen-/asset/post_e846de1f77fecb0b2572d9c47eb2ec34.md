
## Quellcode

Für die Suche benötigen wir auch ein Suchkriterium, wir nutzen eine TextBox zur Eingabe und eine Schaltfläche für den Postback der Seite (erst dann werden auch die Daten gefiltert).

### BEISPIEL: Filtern nach Produktnamen

Die Anbindung an das EDM für EntityDataSource-Control realisieren:

```xml
<asp:EntityDataSource ID="EntityDataSource1" runat="server"
    ConnectionString="name=NorthwindEntities"
    DefaultContainerName="NorthwindEntities" EnableFlattening="False"
    EntitySetName="Products">
</asp:EntityDataSource>
```

Hier die Parametrierung des QueryExtenders:

```xml
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1"
    runat="server">
</asp:QueryExtender>
```

Wir haben einen SearchExpression, der auf das Feld ProductName angewendet wird, Quelle ist die TextBox1:

```xml
<asp:SearchExpression DataFields="ProductName" SearchType="StartsWith">
    <asp:ControlParameter ControlID="TextBox1" />
</asp:SearchExpression>
</asp:QueryExtender>
```

Hier noch die Definition der TextBox und der Schaltfläche:

```xml
<asp:TextBox ID="TextBox1" runat="server"></asp:TextBox>
<asp:Button ID="Button1" runat="server" Text="Button" />
<asp:GridView ... />
```

Nach dem Start werden zunächst alle Einträge angezeigt, geben Sie jetzt beispielsweise ein "C" in die TextBox ein und klicken Sie auf die Schaltfläche, so wird ein Postback zum Server ausgelöst und Sie erhalten die gefilterte Datenmenge:

| ProductID | ProductName | SupplierID | CategoryID | QuantityPerUnit | UnitPrice |
|---|---|---|---|---|---|
| 1 | Chai | 1 | 1 | 10 boxes x 20 bags | 18,0000 |
| 2 | Chang | 177 | 1 | 24 - 12 oz bottles | 19,0000 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22,0000 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21,3500 |
| 18 | Carnarvon Tigers | 7 | 8 | 16 kg pkg. | 62,5000 |
| 38 | Cote de Blaye | 18 | 1 | 12 - 75 cl bottles | 263,500 |
| 39 | Chartreuse verte | 18 | 1 | 750 cc per bottle | 18,0000 |
| 48 | Chocolate | 22 | 3 | 10 pkgs. | 12,7500 |
| 60 | ... | ... | ... | ... | ... |

Bei einer Bereichssuche mittels RangeExpression werden logischerweise auch zwei Vorgabewerte (für Min und Max) erwartet, hier könnten Sie beispielsweise zwei TextBoxen anbinden. Ob der Bereich die Grenzen mit einschließt, können Sie über die Attribute MinType/MaxType (Inclusive, Exclusive, None) festlegen.

### BEISPIEL: Filtern mit Bereich

Verwenden Sie in diesem Fall einen RangeExpression:

```xml
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1" runat="server">
<asp:SearchExpression DataFields="ProductName" SearchType="StartsWith">
<asp:ControlParameter ControlID="TextBox1" />
</asp:SearchExpression>
</asp:QueryExtender>
```

Bestimmen Sie zunächst das Datenfeld (DataField) sowie die Bereichsgrenzen (MinType, MaxType):

```xml
<asp:RangeExpression DataField="UnitPrice" MinType="Inclusive" MaxType="Inclusive">
```

Hier werden die Werte zweier TextBoxen für Min und Max verwendet:

```xml
<asp:ControlParameter ControlID="TextBox2" />
<asp:ControlParameter ControlID="TextBox3" />
</asp:RangeExpression>
</asp:QueryExtender>
```

Möchten Sie nach Eigenschaften filtern, bietet sich ein PropertyExpression an, wie es das folgende Beispiel zeigt:

### BEISPIEL: Filtern nach Eigenschaft

In Abhängigkeit von der CheckBox1 sollen nur Produkte angezeigt werden, die die Option "discontinued" haben:

```xml
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1" runat="server">
<asp:PropertyExpression>
<asp:ControlParameter Name="Discontinued" ControlID="CheckBox1" />
</asp:PropertyExpression>
</asp:QueryExtender>
```

Last, but not least, können Sie auch Ihre C#-Kenntnisse einbringen, indem Sie eine eigene Filter-Methode definieren, die Sie per CustomExpression einbinden:

### BEISPIEL: Filtern mit Ereignis

Hier verweisen Sie auf die C#-Methode:

```xml
<asp:CustomExpression OnQuerying="MeinFilter" />
```

Der C#-Code:

```csharp
using System.Web.UI.WebControls.Expressions;

public partial class Bsp_QueryExtender : System.Web.UI.Page
{
    protected void MeinFilter(object sender, CustomExpressionEventArgs e)
    {
        e.Query = from p in e.Query.Cast<NorthwindModel.Products>()
                  where p.ProductName.Contains("coco")
                  select p;
    }
}
```

| ProductID | ProductName | SupplierID | CategoryID | QuantityPerUnit | UnitPrice | UnitsInStock |
|---|---|---|---|---|---|---|
| 19 | Teatime Chocolate Biscuits | 8 | 3 | 10 boxes x 12 pieces | 9,2000 | 25 |
| 48 | Chocolade | 22 | 3 | 10 pkgs. | 12,7500 | 15 |

Dass auch das Sortieren mit Hilfe des QueryExtender-Controls kein Problem ist, zeigt das folgende kurze Beispiel:

### BEISPIEL: Sortieren nach der Spalte ProductName

```xml
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1"
    runat="server">
    <asp:OrderByExpression DataField="ProductName" Direction="Descending" />
</asp:QueryExtender>
```

## R488 Tipps & Tricks

### Ärger mit Leerzeichen in URLs vermeiden

Erstellen Sie in Ihrer Webanwendung Hyperlinks per Code und enthalten die betreffenden Verweise Sonderzeichen (z.B. Leerzeichen), kann der Link unter Umständen nicht aufgerufen werden. In diesem Fall sollten Sie alle Leerzeichen durch den Code "%20" ersetzen.

### BEISPIEL: Ersetzen von Leerzeichen

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    string url = "Mein neues Verzeichnis/bild1.bmp";
    url = url.Replace(" ", "%20");
    Response.Write("<img id1 src=" + url + ")");
}
```

## Testen, ob der Nutzer angemeldet ist

Möchten Sie in Ihrer ASP.NET-Anwendung kontrollieren, ob ein Nutzer auch angemeldet ist, können Sie dies mit User.Identity.IsAuthenticated realisieren

### BEISPIEL: Test auf Anmeldung

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (User.Identity.IsAuthenticated)
    {
        Response.Write("Nutzer angemeldet!");
    }
}
```

## Den Namen des aktuellen Nutzers ermitteln

Den Namen des aktuellen Benutzers und dessen Anmeldungsart können Sie über das User.Identity-Objekt ermitteln.

### BEISPIEL: Abfrage von Nutzernamen und Anmeldungsart

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (User.Identity.IsAuthenticated)
    {
        Response.Write("Angemeldeter Nutzer: " + User.Identity.Name.ToString() + "<br/>");
        Response.Write("Anmeldungsart: " + User.Identity.AuthenticationType);
    }
}
```

Nach erfolgreicher Anmeldung per Windows Forms-Authentifizierung erhalten Sie beispielsweise folgende Ausgaben:

Angemeldeter Nutzer: doberenz
Anmeldungsart: Forms

## Eine zufällige Datei zur Anzeige auswählen

Wer etwas Abwechslung in die Optik seiner Programme bringen möchte, kann z.B. Hintergründe mit zufällig ausgewählten Grafiken füllen. Doch wie wird eine solche Funktionalität realisiert?

Erstellen Sie in Ihrem Webprojekt zunächst ein Unterverzeichnis “Bilder”, in das Sie die gewünschten Grafiken kopieren (siehe folgende Abbildung).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1406_0.png)

Mit dem Laden des Formulars können Sie jetzt die Liste der verfügbaren Dateien ermitteln und per Zufallsgenerator eine davon auswählen).

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    Random rnd = new Random();
}
```

Dateinamen bestimmen:

```csharp
DirectoryInfo dirInfo = new System.IO.DirectoryInfo(Server.MapPath("Bilder"));
FileInfo[] fi = dirInfo.GetFiles("*.*");
```

Dateiauswahl per Zufallszahlengenerator:

```csharp
Image1.ImageUrl = "Bilder/" + fi[rnd.Next(fi.GetUpperBound(0) + 1)].Name;
```

## Einen Datei speichern unter-Dialog anzeigen lassen

Nicht in jedem Fall sollen bestimmte Dateitypen (PDF, Grafik etc.) gleich direkt im Browser angezeigt werden. Viel besser ist hier die Anzeige eines Datei speichern unter...-Dialogs bzw. die Option zur Auswahl desselben.

BEISPIEL: Nach Klick auf eine Schaltfläche soll die Datei Hilfe.pdf heruntergeladen werden (nicht im Browser angezeigt)

```csharp
protected void Button1_Click(object sender, EventArgs e)
{
    Response.Clear();
    Response.AppendHeader("content-disposition", "attachment; filename=Hilfe.pdf");
    Response.ContentType = "application/pdf";
    Response.WriteFile(Server.MapPath("Hilfe.pdf"));
    Response.Flush();
    Response.End();
}
```
