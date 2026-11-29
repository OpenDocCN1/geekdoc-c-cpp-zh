
![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1345_0.png)

Warum das `PlaceHolder`-Control? Wie es der Name schon andeutet, fungiert das Control als Platzhalter für andere Controls bzw. HTML-Ausgaben, in unserem Fall für die zu erstellenden `Buttons`. Sehr praktisch ist das Control, wenn Sie es beispielsweise in Tabellen einfügen. So brauchen Sie sich nicht um die spätere Positionierung der neu erstellten Controls zu kümmern.

## Quelltext

Mit dem Laden des Formulars erstellen wir neue Instanzen der `Button`-Klasse:

```
protected void Page_Load(object sender, EventArgs e)
{
    for (int i = 1; i < 11; i++)
    {
        Button btn = new Button();
    }
}
```

Beschriftung und Größe bestimmen:

```
btn.Text = "Button Nr " + i.ToString();
btn.Width = 100;
```

Einfügen an der Position des Platzhalters:

```
PlaceHolder1.Controls.Add(btn);
```

Ereignismethode zuweisen:

```
btn.Click += new EventHandler(Button1_Click);
}
}
```

Die Ereignismethode:

```
protected void Button1_Click(object sender, EventArgs e)
{
    ListBox1.Items.Add((sender as Button).Text + " wurde angeklickt!");
}
```

## Test

Klicken Sie auf die Schaltflächen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1346_0.png)

## Bemerkung

Eine weitere geeignete Alternative mit der Möglichkeit, Controls einfach zu positionieren, bietet sich mit dem Table-Control an.

### BEISPIEL: Einfügen einer Schaltfläche in die erste Zeile, zweite Spalte

```
protected void Page_Load(object sender, EventArgs e)
{
    Button btn1 = new Button();
    btn1.Text = "Test";
    btn1.Width = 75;
    Table1.Rows[0].Cells[1].Controls.Add(btn1);
}
```

Das Ergebnis:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1346_1.png)

HINWEIS: Die betreffende Zelle, bzw. die erforderlichen Zeilen und Spalten, müssen Sie vorher natürlich erstellen!

## R470 Doppelklicks auf Schaltflächen verhindern

Leidgeprüfte Programmierer werden ein Lied davon singen können. Es gibt immer ungeduldige Anwender, denen es nicht schnell genug geht. Also muss eben mehrfach auf die Schaltfläche geklickt werden. Dass dies den eigenen Programmen, bzw. deren Logik, nicht unbedingt förderlich ist, dürfte auf der Hand liegen.

Wie Sie mit wenig Aufwand dieses Problem in den Griff bekommen, zeigt das folgende Rezept.

## Oberfläche

Lediglich ein Web Form mit einem HTML-Button und (zum Vergleich) einem Standard-Button wird gebraucht. Wechseln Sie nach dem Einfügen des HTML-Buttons in die Quelltext-Ansicht (nicht Quellcode) und ergänzen Sie folgende Attribute für den Button:

```
<input id="Button3" type="button" value="Button" (ohne Doppelklick) onclick="this.disabled=true;" onserverclick="Button_Click" runat="server" />
```

Im Einzelnen: Mit der Anweisung "this.disabled=true;", sperren wir schon beim Client den Button, zusätzlich weisen wir noch ein Server-Ereignis zu (die eigentliche Verarbeitung).

## Quelltext

Für die Demonstration verwenden wir eine etwas länger laufende mathematische Berechnung:

```
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!this.IsPostBack) Session["Klicks"] = 0;
    }

    public void Ausgabe()
    {
        Session["Klicks"] = (int)Session["Klicks"] + 1;
        Response.Write("Vor Routine" + System.DateTime.Now.ToString() + "<br>");
        double r = 0;
        for (int i = 0; i < 100000000; i++)
        r = Math.Sqrt(Math.Sin(r + 0.5) + Math.Cos(r - 0.5));
        Response.Write("Nach " + System.DateTime.Now.ToString() + "<br>");
        Response.Write("Klicks: " + Session["Klicks"] + "<br>");
    }
}
```

## Der gesperrte Button:

```
protected void Button2_Click(object sender, EventArgs e)
{
    Ausgabe();
}
```

## Der Standard-Button:

```
protected void Button1_Click(object sender, EventArgs e)
{
    Ausgabe();
}
}
```

## Test

Nach dem Start klicken Sie bitte auf beide Schaltflächen. Der HTML-Button wird für die Dauer der Verarbeitung auf dem Server gesperrt, der Standard-Button hingegen ermöglicht weitere Klicks:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1348_0.png)

## R471 Das Browserfenster per Client-Skript schließen

Wer seiner ASP.NET-Anwendung auch das Look & Feel einer normalen Desktop-Anwendung verpassen möchte, der kann mit einem kleinen Client-Skript problemlos auch das aktuelle Browserfenster schließen.

### Oberfläche

Fügen Sie dem Web Form einen Button hinzu, und definieren Sie dessen OnClientClick-Eigenschaft mit

```
window.close();
```

### Test

Klicken Sie auf den Button, sollte der Browser eine Sicherheitsabfrage anzeigen.

Ein Test im Firefox-Browser bringt allerdings nicht das gewünschte Ergebnis. Hier können Sie mit folgender OnClientClick-Eigenschaft punkten:

```
javascript:window.open('','_parent','');window.close();
```

> > HINWEIS: In diesem Fall wird nicht einmal die folgende Sicherheitsabfrage angezeigt.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1349_0.png)

## R472 Ein einfaches ASP.NET User Control programmieren

ET ist Komponentenprogrammierung pur, und so wollen wir es nicht versäumen, auch unter ASP.NET die Grundzüge der Komponenten-Programmierung an einem einfachen Beispiel darzustellen.

Ein ziemlich einfacher Rechner soll Ihnen den Einstieg in die Programmierung von User Controls demonstrieren.

## Oberfläche (User Control)

Erzeugen Sie zunächst ein neues Web-Projekt und fügen Sie ein leeres Web-Control hinzu (Menüpunkt Website|Neues Element hinzufügen|Web-Benutzersteuerelement).

Fügen Sie in das neu erstellte User Control zwei TextBox-Controls, eine DropDownList und ein Label ein:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1349_1.png)

Der DropDownList können Sie bereits jetzt über die Eigenschaft Items die Werte +-, *, / zuweisen.

## Quellcode (User Control)

Die Berechnung (Methode calc) nehmen wir im User Control vor, der Aufruf dieser Routine bleibt jedoch dem übergeordneten Programm vorbehalten:

```
...
using System.Web.UI.HtmlControls;

public partial class MeinUserControl : System.Web.UI.UserControl
{

Die extern verfügbare Methode:

public Single Calc()
{
    Single a = Convert.ToSingle(TextBox1.Text);
    Single b = Convert.ToSingle(TextBox2.Text);
    Single c = 0;
    switch (DropDownList1.SelectedValue)
    {
        case "*":
            c = a * b;
            break;
        case "-":
            c = a - b;
            break;
        case "+":
            c = a + b;
            break;
        case "/":
            c = a / b;
            break;
    }
    Label1.Text = c.ToString();
    return c;
}
}
```

Beim Start initialisieren wir das Control:

```
protected void Page_Load(object sender, EventArgs e)
{
    Label1.Text = "";
}
```

## Oberfläche (Default.aspx)

Um ein User Control zu verwenden genügt es, wenn Sie dieses per Drag & Drop in das Web Form einfügen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1351_0.png)

Wie Sie sehen, sind sofort alle enthaltenen Controls sichtbar, das Control ist bereits voll verwendbar!

Zum Aufruf der Methode calc nutzen wir den obigen Button:

```
protected void Button1_Click(object sender, EventArgs e)
{
    MeinUserControl1.Calc();
}
```

## Test

Starten Sie die Anwendung, fügen Sie sinnvolle Werte in die TextBoxen ein und klicken Sie zum Abschluss auf den Button. Die Berechnung wird gestartet und das Ergebnis im Label1 angezeigt.

## Bemerkung

Bisher gibt sich unser User Control noch recht "verschlossen", deshalb wollen wir zwei neue Eigenschaften hinzufügen, mit denen von "außen" auf die TextBoxen zugegriffen werden kann. Erweitern Sie dazu die Klassendefinition des Controls um folgende Anweisungen:

```
...
public partial class MeinUserControl : System.Web.UI.UserControl
{
Single _a = 0;
Single _b = 0;
public Single ParameterB
{
    get { return _b; }
    set
    {
        _b = value;
        TextBox2.Text = _b.ToString();
    }
}

public Single ParameterA
{
    get { return _a; }
    set
    {
        _a = value;
        TextBox1.Text = _a.ToString();
    }
}
}
```

Nach dem Aktualisieren des User Controls sollten im Eigenschaften-Fenster auch die beiden neuen Eigenschaften auftauchen:

| Eigenschaft | Wert |
|---|---|
| (ID) | MeinUserControl1 |
| ParameterA | 17 |
| ParameterB | 23 |
| runat | server |
| **Verhalten** | |
| EnableTheming | True |
| EnableViewState | True |
| Visible | True |

## R473 Grafikausgaben per User Control realisieren

Sicher hat der eine oder andere von Ihnen schon eine Möglichkeit vermisst, in Web Forms Grafiken zur Laufzeit zu erzeugen.

Notlösungen, wie Sie in diversen Web-Foren angeboten werden (Bitmaps erzeugen, auf der Platte speichern und dann an den Client senden), sind weder befriedigend, noch können Sie damit auf Dauer glücklich werden (wollen sollen die Grafiken gelöscht werden, Zugriffsprobleme etc.).

Aus diesem Grund möchten wir Ihnen im Folgenden ein User Control vorstellen, das eine beliebigen Bitmap im GIF-Format (Sie können auch PNG verwenden) an den Client senden kann. Das Control soll sich um das Handling und das Speichern der Grafik kümmern, die Bitmap selbst
