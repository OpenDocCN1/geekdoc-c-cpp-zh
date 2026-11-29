Wie Sie mit wenig Aufwand dieses Problem in den Griff bekommen, zeigt das folgende Rezept.

# Oberfläche

Lediglich ein Web Form mit einem HTML-Button und (zum Vergleich) einem Standard-Button wird gebraucht. Wechseln Sie nach dem Einfügen des HTML-Buttons in die Quelltext-Ansicht (nicht Quellcode) und ergänzen Sie folgende Attribute für den Button:

```
<input id="Button3" type="button" value="Button" (ohne Doppelklick) onclick="this.disabled=true;" onserverclick="Button_Click" runat="server" />
```

Im Einzelnen: Mit der Anweisung "this.disabled=true;", sperren wir schon beim Client den Button, zusätzlich weisen wir noch ein Server-Ereignis zu (die eigentliche Verarbeitung).

# Quelltext

Für die Demonstration verwenden wir eine etwas länger laufende mathematische Berechnung:

```
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if ((this.IsPostBack) Session["Klicks"] = 0;
    }

    public void Ausgabe()
    {
        Session["Klicks"] = (int)Session["Klicks"] + 1;
        Response.Write("Vor Routine" + System.DateTime.Now.ToString() + "<br>");
        double r = 0;
        for (int i = 0; i < 100000000; i++)
        r = Math.Sqrt(Math.Sin(r + 0.5) + Math.Cos(r - 0.5));
        Response.Write("Nach " + Session["DateTime.Now.ToString() + "<br>");
        Response.Write("Klicks: " + Session["Klicks"] + "<br>");
    }
```

# Der gesperrte Button:

```
protected void Button2_Click(object sender, EventArgs e)
{
    Ausgabe();
}
```

# Der Standard-Button:

```
protected void Button1_Click(object sender, EventArgs e)
{
    Ausgabe();
}
}
```