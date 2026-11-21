from the Folder, Open menu item.
Here are the fields.

Click here to view code image

```
private DirectoryImageList _imgList;
private string _path =
    Environment.GetFolderPath
    (Environment.SpecialFolder.MyPictures);
```

Note that we have defaulted our path to the Pictures folder. To load the list object, we write a ResetList method in our MainWindow class.

Click here to view code image

```
private void ResetList()
{
    _imgList = new DirectoryImageList( _path );
}
```

Referring to our earlier discussion on data binding, we round things off by adding a few lines of code to the MainWindow constructor: an initial call to ResetList and a call to assign the data context to the Images property from the DirectoryImageList instance.

Click here to view code image

```
public MainWindow()
{
    InitializeComponent();
    ResetList();
    this.DataContext = _imgList.Images;
}
```

If we run the application now, we see a familiar sight (as in Figure 21.30): the data binding is working but isn't quite the presentation format we want.

![](bbox=[0.17, 0.58, 0.84, 0.88])

FIGURE 21.30 Initial data binding results.