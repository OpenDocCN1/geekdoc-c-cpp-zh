```
private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    SaveRating();
}
```

```
private async void SaveRating()
{
    var file =
        await KnownFolders.PicturesLibrary.GetFileAsync(_imageFile.FileName);
    var fileProperties = await file.Properties.GetImagePropertiesAsync();
    fileProperties.Rating = (uint)this.RatingSlider.Value;
    await fileProperties.SavePropertiesAsync();
}
```