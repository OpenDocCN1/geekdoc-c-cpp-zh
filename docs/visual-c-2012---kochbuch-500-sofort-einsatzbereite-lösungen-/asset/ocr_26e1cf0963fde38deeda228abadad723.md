# Quelltext

```
public partial class Form1 : Form
{
    protected override void OnLoad(System.EventArgs e)
    {

```

Zu Beginn gibt es allerhand zu tun:

Zunächst werden alle Panel-Komponenten "herausgefischt", sie erhalten eine rote Farbe und ihre Tag-Eigenschaft wird als Index (1, 2, 3 ...) verwendet:

```
int index = 0;
for (int i = 0; i < this.Controls.Count; i++)
{
    object o = Controls[i];
    if (o.GetType().Name == "Panel")
    {
        Panel p = (Panel)o;
        p.BackColor = Color.Red;
        p.Tag = index.ToString();
        index++;
    }
}
}
```

HINWEIS: Obiger Code könnte entfallen, wenn Sie BackColor = Red sowie die Tag-Eigenschaft (1, 2, 3 ...) bereits im Eigenschaften-Fenster zuweisen.

Als nächstes werden die Eventhandler panelPaint und panelClick für das Paint- und das Click-Ereignis aller Panels angemeldet:

```
panel1.Paint += new PaintEventHandler(panelPaint);
```

Für die weiteren Anmeldungen verwenden wir die verkürzte Notation:

```
panel12.Paint += panelPaint; panel13.Paint += panelPaint; panel14.Paint += panelPaint;
panel15.Paint += panelPaint; panel16.Paint += panelPaint; panel17.Paint += panelPaint;
panel18.Paint += panelPaint; panel19.Paint += panelPaint;
panel1.Click += panelClick; panel2.Click += panelClick; panel3.Click += panelClick;
panel4.Click += panelClick; panel5.Click += panelClick; panel6.Click += panelClick;
panel7.Click += panelClick; panel8.Click += panelClick; panel9.Click += panelClick;
base.OnLoad(e);
}
```

Der gemeinsame Eventhandler für das Paint-Ereignis der Panels:

```
private void panelPaint(object sender, PaintEventArgs e)
{
    Panel p = (Panel)sender;

```