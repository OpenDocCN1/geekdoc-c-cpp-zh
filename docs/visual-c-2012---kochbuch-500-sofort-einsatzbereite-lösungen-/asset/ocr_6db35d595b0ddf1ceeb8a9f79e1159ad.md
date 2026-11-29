Dass es sich um ein DetailView-Control handelt, haben Sie sicher bereits erkannt. Die Breite des Controls legen Sie mit 100% fest, die Spaltenbreiten lassen sich über ControlStyle (z.B. 60%) anpassen.

Zusätzlich müssen wir noch die Datenauswahl realisieren. Dazu verwenden wir einen SELECT-Parameter (Kundencode), den wir vom Hauptformular per QueryString an das Detailformular weiterreichen.

Die Zuordnung Parameter/QueryString:

![](bbox=[0.11, 0.27, 0.88, 0.69])

# ## Quellcode

Wie schon erwähnt, kommen wir an dieser Stelle mit ASP.NET-Programmierung nicht weit, um die notwendigen Clientskripte können wir uns aber kümmern:

```
```csharp
protected void GridView2_RowDataBound(object sender, GridViewRowEventArgs e)
{
    if (e.Row.RowType == DataControlRowType.DataRow)
    {
```
```