The LoadBitmapResource method creates a bitmap by opening a resource stream and uses data read from that stream to create a bitmap. This method gets a reference to the program's assembly by calling a static method in the Assembly class named GetExecutingAssembly. After creating a bitmap, the stream can be closed. Once a bitmap has been created, it is self-contained and needs no external data. That is why we can close the stream once the Bitmap object has been created.

The DisposeBitmap method deletes the bitmap to free up its associated memory. It does this by calling the Dispose method for a Bitmap object. There are only a few situations in which it is mandatory to call the Dispose method.27 Sometimes, however, it is still a good idea—even if it is not, strictly speaking, required. Bitmaps can be large, so we suggest you consider explicitly deleting bitmaps, as we have done in our sample. Among the factors to consider are the size of your bitmaps and the number of bitmaps. We suggest that you explicitly delete bitmaps when you have either many small bitmaps or a few large bitmaps.

We call our two methods using code such as the following:

```
```csharp
private void
mitenResourceCup_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("CUP.BMP");
    Invalidate();
}
```
```

After cleaning up the old bitmap, we create a new bitmap and request a Paint event by calling the Invalidate method.

Next, we discuss image file size, and how to save memory by changing the format you use for your images.

# 11.3.3.6 Image File Sizes

Bitmaps can occupy a lot of memory, which can create problems in a memory-scarce environment such as Windows CE. When placing bitmaps in resources, we recommend that you test different formats and use the smallest one. To provide a starting point, we conducted some tests with three 100 × 100-pixel images stored in different formats. Table 11.10 summarizes our results, which provide the size in bytes for each image file.

27. The only situation requiring a call to the Dispose method is to release a Graphics object obtained in a control by calling the CreateGraphics method.