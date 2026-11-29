# Oberfläche

Ein Windows _Form_, ein _TrackBar_ sowie eine Grafik, die Sie als Ressource einbinden. Das _TrackBar_-Maximum legen Sie mit 100 fest.

# Quelltext

```
using System.Drawing.Imaging;

public partial class Form1 : Form
{
    private Bitmap bmp;
    public Form1()
    {
        InitializeComponent();
    }

    Das Flackern unterbinden:
    SetStyle(ControlStyles.UserPaint, true);
    SetStyle(ControlStyles.AllPaintingInWmPaint, true);
    SetStyle(ControlStyles.DoubleBuffer, true);

    Bild aus den Ressourcen laden:
    }
    bmp = GDI_Samples.Properties.Resources._80080003558;

    Das Bild zeichnen:
    protected override void OnPaint(PaintEventArgs e)
    {
    }

    Der Bitmap werden neue Attribute (eine ColorMatrix) zugewiesen:
    ImageAttributes iattr = new ImageAttributes();
    ColorMatrix m = new ColorMatrix();

    Hier wird die Transparenz festgelegt:
    m.Matrix33 = trackBar1.Value / 100f;
    iattr.SetColorMatrix(m);

    Leider ist die benötigte Überladung der DrawImage-Methode etwas umfangreich:
    e.Graphics.DrawImage(bmp, new Rectangle(0, 0, bmp.Width, bmp.Height), 0, 0,
    bmp.Width, bmp.Height, GraphicsUnit.Pixel, iattr);
    }

    Zu guter Letzt müssen wir noch die Bildaktualisierung erzwingen:
    private void trackBar1_Scroll(object sender, EventArgs e)
    {
        this.Invalidate();
    }
}
```