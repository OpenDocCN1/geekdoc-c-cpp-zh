```
private void buttonRotate_Click(object sender, RoutedEventArgs e)
{
    CachedBitmap cache = new CachedBitmap((BitmapSource)image1.Source,
        BitmapCreateOptions.None, BitmapCacheOption.OnLoad);
    image1.Source = new TransformedBitmap(cache, new RotateTransform(90));
}
```