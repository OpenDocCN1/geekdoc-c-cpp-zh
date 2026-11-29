| Eigenschaft | Wert |
|---|---|
| Darstellung | |
| BalloonTipIcon | Info |
| BalloonTipText | Hallo World |
| BalloonTipTitle | Information |
| Icon | (Symbol) |
| Text | Buch-Test |
| Daten | |
| ApplicationSettings | |
| Tag | |
| Entwurf | |
| Name | notifyIcon1 |
| GenerateMember | True |
| Modifiers | Private |
| Verstecken | |
| ContextMenuStrip | contextMenuStrip1 |

Dem ContextMenuStrip1 fügen Sie bitte zwei Einträge (Information und Ende) hinzu. Timer1 ist dafür verantwortlich, Form1 nach 3 Sekunden zu schließen, Timer2 zeigt nach 10 Sekunden eine Statusmeldung im TNA (BalloonTip) an.

# Quelltext (Form1)

```
public partial class Form1 : Form
{
}

Schließen der Anwendung über das Kontextmenü:
private void toolStripMenuItem1_Click(object sender, EventArgs e)
{
    Close();
}

Anzeige von Form2 als Dialog:
private void toolStripMenuItem2_Click(object sender, EventArgs e)
{
    using (Form2 f2 = new Form2())
    {
        f2.ShowDialog();
    }
}

Ausblenden von Form1 nach 3 Sekunden und starten von Timer2:
private void timer1_Tick(object sender, EventArgs e)
{
    timer1.Stop();
    timer2.Start();
    this.Hide();
}
```