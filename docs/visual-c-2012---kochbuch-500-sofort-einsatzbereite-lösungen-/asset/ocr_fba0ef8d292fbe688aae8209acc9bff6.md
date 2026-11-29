# R281 Rechtecke und Ellipsen zeichnen

Das Graphics-Objekt der System.Drawing-Klassenbibliothek verfügt über zahlreiche Grafikmethoden. Neben dem Zeichnen einer Linie werden vom Grafikprogrammierer besonders häufig Rechtecke und Ellipsen/Kreise benötigt.

Auch die Lösung eines weiteren Problems soll demonstriert werden: Das Wiederherstellen der Zeichnung nach vorübergehendem Verdecken durch ein anderes Formular unter Verwendung des Paint-Ereignisses.

Um die Vielfalt der Lösungsmöglichkeiten zu demonstrieren, wollen wir sowohl auf ein Formular als auch auf eine PictureBox zeichnen und dabei unterschiedliche Techniken zum Erzeugen von Grafikobjekten demonstrieren.

# Oberfläche

Außem einem Button brauchen wir unten rechts eine PictureBox, deren BorderStyle-Eigenschaft wir der besseren Übersicht wegen auf Fixed3D setzen.

# Quellcode

Zunächst wollen wir auf das Formular zeichnen. Den Aufruf der Grafikfunktionen verlegen wir in die OnPaint-Methode des Formulars, die wir zu diesem Zweck überschreiben. Über den Parameter e wird der Methode das Graphics-Objekt des Formulars übergeben:

```
public partial class Form1 : Form
{
    protected override void OnPaint(PaintEventArgs e)
    {
        Rectangle rec = new Rectangle();
        rec.X = 10; rec.Y = 10; // linke obere Ecke
        rec.Width = 200; rec.Height = 100;
        e.Graphics.DrawRectangle(Pens.Blue, rec);
        e.Graphics.FillEllipse(Brushes.Green, rec);
        base.OnPaint(e);
    }
}
```

Als alternative Variante zeichnen wir die gleichen Figuren – allerdings mit anderen Farben bzw. Füllungen – in die PictureBox. Zur Abwechslung verwenden wir hier direkt die Paint-Ereignisprozedur, nehmen einen Konstruktor für das Rectangle-Objekt und leisten uns auch den Luxus extra angelegter Pen- und Brush-Objekte.

```
private void pictureBox1_Paint(object sender, PaintEventArgs e)
{
    Rectangle rec = new Rectangle(10, 10, 200, 100);
    SolidBrush b = new SolidBrush(Color.Yellow);
    e.Graphics.FillRectangle(b, rec);
}
```