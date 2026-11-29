```
Image img = new Bitmap(Screen.PrimaryScreen.WorkingArea.Width,
Screen.PrimaryScreen.WorkingArea.Height);
Graphics g1 = Graphics.FromImage(img);
IntPtr dc1 = GetDC(0);
IntPtr dc2 = g1.GetHdc();
BitBlt(dc2, 0, 0, Screen.PrimaryScreen.WorkingArea.Width,
Screen.PrimaryScreen.WorkingArea.Height, dc1, 0, 0, SRCCOPY);
ReleaseDC(0, dc1);
g1.ReleaseHdc(dc1);
pictureBox1.Image = img;
this.Visible = true;
}
...
```

# Test

Starten Sie das Programm und probieren Sie die beiden Varianten aus:

![](bbox=[0.11, 0.44, 0.7, 0.71])

# R299 Auf dem Windows-Desktop zeichnen

Das folgende Rezept demonstriert, wie Sie für einen vorhandenen DC (Device Context), in diesem Fall den Windows-Desktop, ein Graphics-Objekt erzeugen und verwenden.

# Oberfläche

Wieder einmal brauchen wir lediglich ein Windows Form und einen Button.