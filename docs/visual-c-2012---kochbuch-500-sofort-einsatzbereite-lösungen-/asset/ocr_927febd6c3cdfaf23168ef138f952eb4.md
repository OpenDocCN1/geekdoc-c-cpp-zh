```
return (byte)Value;
}

public static void Brightness(Bitmap bmp, short Value)
{
    Byte[] ar = new Byte[256];
```

Zunächst die Tabelle berechnen:

```
for (int i = 0; i < 256; i++)
    ar[i] = normiere(i + Value);
BitmapData bmpData;
bmpData = bmp.LockBits(new Rectangle(0, 0, bmp.Width, bmp.Height),
    ImageLockMode.ReadWrite, PixelFormat.Format32bppRgb);
unsafe
{
    byte* ptr = (byte*)bmpData.Scan0;
    int size = bmp.Height * bmp.Width;
    for (int i = 0; i < size; i++)
    {
        ptr[0] = ar[ptr[0]];
        ptr[1] = ar[ptr[1]];
        ptr[2] = ar[ptr[2]];
        ptr += 4;
    }
}
bmp.UnlockBits(bmpData);
}
```

BEISPIEL: Um den Kontrast eines Bildes zu erhöhen, normieren wir zunächst die Farbwerte, indem wir diese in einen Integerwert umwandeln und 128 abziehen. Den resultierenden Wert multiplizieren wir mit einem konstanten Faktor, nachfolgend wird die Normierung durch Addition von 128 wieder aufgehoben. Da wir die Gleitkomma-Operationen nicht für jeden Pixel ausführen möchten (Performance!), verwenden wir wieder ein Array (LUT), in welchem wir die Farbwerte vorberechnen.

Zunächst die Tabelle berechnen:

```
public static void Contrast(Bitmap bmp, Single Value)
{
    Byte[] ar = new Byte[256];
    Value = 1 + Value / 100;
```

```
for (int i = 0; i < 256; i++) ar[i] = normiere((int)((i - 128) * Value) + 128);
BitmapData bmpData;
bmpData = bmp.LockBits(new Rectangle(0, 0, bmp.Width, bmp.Height),
    ImageLockMode.ReadWrite, PixelFormat.Format32bppRgb);
unsafe
{
    byte* ptr = (byte*)bmpData.Scan0;
```