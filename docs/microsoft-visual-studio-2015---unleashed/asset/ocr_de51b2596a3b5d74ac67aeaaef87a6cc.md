```
public async void SetImage(StorageFile file)
{
    IRandomAccessStream fileStream =
        await file.OpenAsync(Windows.Storage.FileAccessMode.Read);
    BitmapImage bitmap = new BitmapImage();
    bitmap.SetSource(fileStream);
    Image = bitmap;
}
```