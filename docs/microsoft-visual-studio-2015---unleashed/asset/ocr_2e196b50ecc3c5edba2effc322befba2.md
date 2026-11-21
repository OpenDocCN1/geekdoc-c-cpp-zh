```
private void ImagesGridView_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    //Navigate to the next page, passing the selected image along.
    //Cast selected item to ImageFile.
    ImageFile image = (ImageFile)ImageGridView.SelectedItem;
    this.Frame.Navigate(typeof(ImagePage), image);
}
}
}
```