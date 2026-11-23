This C# example program uses the Directory.GetFiles method from System.IO namespace and display file name on ListBox control which is created same year of selected year.

# Calendar control – C# Code

```
private void Calendar_MouseDoubleClick(object sender, MouseButtonEventArgs e)
{
    // Clear the all list box items in ListBox object
    listBox1.Items.Clear();
    label1.Content =
    Calendar1.SelectedDate?.ToString("dd/MMM/yyyy");
    // Got through D: driver and get files by using FileInfo object
    foreach (FileInfo fileInfo in new
    DirectoryInfo("D:\\\\").GetFiles())
    {
        if(fileInfo.CreationTime.Year ==
        Calendar1.SelectedDate?.Year)
        listBox1.Items.Add(fileInfo.Name);
    }
}
```

Here is demonstration of above example. You can see the list of files in D: drive which are created on same year with selected year.

![](bbox=[0.16, 0.73, 0.87, 0.89])