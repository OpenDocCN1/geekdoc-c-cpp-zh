# BEISPIEL: Eine Grafik mit vorgegebener Größe erzeugen

```
...
Metafile mf = new Metafile(@"c:\test.wmf", hdc, new Rectangle(0, 0, 10000, 10000));
```

HINWEIS: Die Maßeinheit für das umschließende Rechteck ist 1/100 mm!

# R297 Einen Fenster-Screenshot erzeugen

Geht es darum, einen Screenshot vom aktuellen Fenster zu erzeugen, kommen Sie um ein wenig GDI-Programmierung nicht herum.

# Oberfläche

Erstellen Sie zunächst eine Oberfläche mit drei Schaltflächen und einer PictureBox (siehe Laufzeitansicht).

# Quelltext

```
using System.Runtime.InteropServices;

public partial class Form1 : Form
{
}

Binden Sie nachfolgende Konstante sowie die GDI-Funktion BitBlt ein:

private const int SRCCOPY = 0x00CC0020;

[DllImport("gdi32.dll")]
public static extern int BitBlt(IntPtr hDestDC, int x, int y, int nWidth,
int nHeight, IntPtr hSrcDC, int xSrc, int ySrc, int dwRop);

Die Routine zum Speichern des Screenshots:

private void Button1_Click(object sender, EventArgs e)
{
    Graphics g1, g2;
    IntPtr dc1, dc2;
    Image img;

Erzeugen einer neuen Bitmap mit den Maßen und der Farbtiefe des aktuellen Fensters:

g1 = this.CreateGraphics();
img = new Bitmap(this.ClientRectangle.Width, this.ClientRectangle.Height, g1);
g2 = Graphics.FromImage(img);
```