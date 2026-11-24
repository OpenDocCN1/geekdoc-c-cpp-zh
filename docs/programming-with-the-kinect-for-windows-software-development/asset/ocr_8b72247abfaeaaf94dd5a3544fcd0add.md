```
{
    var pixelData = new byte[frame.PixelDataLength];

    frame.CopyPixelDataTo(pixelData);

    if (Bitmap == null)
    {
        Bitmap = new WriteableBitmap(frame.Width, frame.Height,
            96, 96, PixelFormats.Bgr32, null);
    }

    int stride = Bitmap.PixelWidth * Bitmap.Format.BitsPerPixel / 8;
    Int32Rect dirtyRect = new Int32Rect(0, 0, Bitmap.PixelWidth, Bitmap.PixelHeight);

    if (frame.Format == ColorImageFormat.RawYuvResolution640x480Fps15)
    {
        if (yuvTemp == null)
        {
            yuvTemp = new int[frame.Width * frame.Height];
        }

        int current = 0;
        for (int uvyyIndex = 0; uvyyIndex < pixelData.Length; uvyyIndex += 4)
        {
            byte u = pixelData[uvyyIndex];
            byte y1 = pixelData[uvyyIndex + 1];
            byte v = pixelData[uvyyIndex + 2];
            byte y2 = pixelData[uvyyIndex + 3];

            yuvTemp[current++] = ConvertFromYUV(y1, u, v);
            yuvTemp[current++] = ConvertFromYUV(y2, u, v);
        }

        Bitmap.WritePixels(dirtyRect, yuvTemp, stride, 0);
    }
    else
    {
        Bitmap.WritePixels(dirtyRect, pixelData, stride, 0);
    }

    RaisePropertyChanged(() => Bitmap);
}
```

The ConvertFromYUV method is used to convert a (y, u, v) vector to an RGB integer. Because this operation can produce out-of-bounds results, you must use the Clamp method to obtain correct values.

The important point to understand about this is how YUV values are stored in the stream. A YUV stream stores pixels with 32 bits for each two pixels, using the following structure: 8 bits for Y1, 8 bits for U, 8 bits for Y2, and 8 bits for V. The first pixel is composed from Y1UV and the second pixel is built with Y2UV.

Therefore, you need to run through all incoming YUV data to extract pixels: