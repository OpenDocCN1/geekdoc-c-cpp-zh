```
using System.Web.UI;
using System.Web.UI.HtmlControls;
using System.Web.UI.WebControls;
using System.Web.UI.WebControls.WebParts;
using System.Xml.Linq;

public partial class _Default : System.Web.UI.Page
{
    private Single gewicht, groeße, bmi;

    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            gewicht = 1;
            groeße = 1;
            bmi = 1;
            TextBox1.Text = gewicht.ToString();
            TextBox2.Text = groeße.ToString();
            TextBox3.Text = bmi.ToString();
        }
    }
}
```

# HINWEIS: Die obige Abfrage der IsPostBack-Eigenschaft des Web Formulars bewirkt, dass nur beim ersten Aufruf der Seiteninhalt aktualisiert wird und nicht bei jedem Neuaufbau der Seite.

Nun müssen wir die Event-Handler für die drei Textboxen erstellen. Da die für Web Forms zuständigen Steuerelemente auf deutlich weniger Ereignisse als ihre Windows Forms-Pendants reagieren, gibt es u.a. auch kein 'KeyUp'-Event. Stattdessen werten wir das TextChanged-Ereignis aus.

Der Rahmencode wird auf die bekannte Weise erstellt: In der Ereignisliste des Eigenschaften-Fensters auf das TextChanged-Event doppelklicken.

Die Gewichts- bzw. die Längen-Änderung (beide Textboxen nutzen das gleiche Ereignis):

```
protected void TextBox1_TextChanged(object sender, EventArgs e)
{
    gewicht = Convert.ToSingle(TextBox1.Text);
    groeße = Convert.ToSingle(TextBox2.Text);
    bmi = gewicht / (groeße * groeße);
    TextBox3.Text = bmi.ToString("0.00");
}
```