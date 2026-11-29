# ResClient

Über das Menü Datei|Hinzufügen|Neues Projekt... fügen Sie eine neue Windows Forms-Anwendung mit dem Namen ResClient hinzu. Auf dem Startformular (Form1) platzieren Sie eine PictureBox und einen Button.

Im Projektmappen-Explorer richten Sie einen Verweis auf ResServer ein (Kontextmenü Verweis hinzufügen...):

![](bbox=[0.11, 0.26, 0.88, 0.53])

# Quellcode (ResClient)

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

# Test

Bevor beide Projekte zusammen kompiliert werden (F5), muss die Clientanwendung zum Startprojekt ernannt werden (Als Startprojekt festlegen im Kontextmenü des Projektmappen-Explorers).