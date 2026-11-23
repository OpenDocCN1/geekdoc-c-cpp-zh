# What Can Go into an Untyped Resource?

This chapter provides an example of putting a bitmap into an untyped resource. But this is not the only type of resource you can create. You can put any custom data into untyped resources, which can then be used to access the data at runtime. When you request an untyped resource, you are provided with a Stream object that you can use as you wish. You might, for example, read a resource into an array of bytes and then parse those bytes in whatever way your application needs: Such resources can be any read-only data that your program needs: tax tables, sports scores, or—as we show in the ShowBitmap sample program—a set of bitmaps.

A benefit of using custom resources is that we have access to data we need at runtime. But when we are not using that data, it does not occupy scarce program memory. This makes custom resources a useful tool in our toolkit for building memory-wise programs.

# LISTING 11.4: Creating Bitmaps from Untyped Manifest Resources

```
private Bitmap LoadBitmapResource(string strName)
{
    Assembly assembly = Assembly.GetExecutingAssembly();
    String strRes = "ShowBitmap." + strName;
    Stream stream = assembly.GetManifestResourceStream(strRes);
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(stream);
    }
    catch { }
    stream.Close();
    return bmp;
}
private void DisposeBitmap(ref Bitmap bmp)
{
    if (bmp != null)
    {
        bmp.Dispose();
    }
    bmp = null;
}
```