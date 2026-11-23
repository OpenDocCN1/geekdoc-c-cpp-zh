```
if (e.Data is DataObject && ((DataObject)e.Data).ContainsFileDropList())
{
    foreach (string itemName in
        ((DataObject)e.Data).GetFileDropList())
    {
        if (Directory.Exists(itemName))
        {
            this.Title += itemName;
            FileInfo [] fileInfo = new DirectoryInfo(itemName).GetFiles
            ();
            listView1.ItemsSource = fileInfo;
        }
    }
}
```

Familiar Drop event, here is a source code of the C# to determine the DragEnter event by using DataObject object if the folder name or file name are dragged over area of ListView control.

# DragEnter event – C# Code

```
private void listView1_DragEnter(object sender, DragEventArgs e)
{
    if (e.Data is DataObject && ((DataObject)e.Data).ContainsFileDropList())
    {
        this.Title = "";
        foreach (string itemName in
            ((DataObject)e.Data).GetFileDropList())
        {
            if (Directory.Exists(itemName))
```