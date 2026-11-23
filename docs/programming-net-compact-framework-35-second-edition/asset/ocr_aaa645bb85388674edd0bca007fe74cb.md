Paul Yao Company). This image is drawn scaled to 50%, an effect made possible by selecting the appropriate version of the DrawImage method.

Our sample program contains a set of bitmap files that are bound to the program files as embedded resources (see Listing 11.7). As with all types of resources, the resource data does not get loaded into memory until we explicitly load the resource. In this program, we load the resource when the user select an item on the program's resource menu. Figure 11.5 shows the bitmap resource that was read from a resource identified as ShowBitmapmap.CUP.BMP, drawn at 400% of its original size.

# LISTING 11.7: Source Code for ShowBitmapmap.cs

```
using System.Reflection; // Needed for Assembly
using System.IO; // Needed for Stream
using System.Drawing.Imaging; // Needed for ImageAttributes
// ...

private Bitmap bmpDraw;
bool bFirstTime = true;
bool bResource = false;
string strResName;

// Draw a bitmap using transparency where the MouseDown
// event is received.
private void FormMain_MouseDown(object sender, MouseEventArgs e)
{
#if false
CreateAndDraw(e.X, e.Y);
#endif
// Get a Graphics object for the form.
Graphics g = CreateGraphics();

// Create a bitmap and a Graphics object for the bitmap.
Bitmap bmpNew = new Bitmap(100, 100);
Graphics gbmp = Graphics.FromImage(bmpNew);

// Clear the bitmap background.
gbmp.Clear(Color.LightGray);

// Create some drawing objects.
Pen penBlack = new Pen(Color.Black);
Brush brBlack = new SolidBrush(Color.Black);
Brush brYellow = new SolidBrush(Color.Yellow);

// Draw onto the bitmap.
gbmp.FillEllipse(brYellow, 0, 0, 98, 98);
gmp.DrawEllipse(penBlack, 0, 0, 98, 98);
```