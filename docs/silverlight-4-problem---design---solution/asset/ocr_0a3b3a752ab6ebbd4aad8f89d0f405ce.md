In the code behind, you also need to add a MouseLeftButtonDown event handler, which is responsible for the actual printing of the DataGrid control.

```
PrintEntryMenu.MouseLeftButtonDown += new MouseButtonEventHandler(PrintEntryMenu_MouseLeftButtonDown);
```

Code snippet FoodLog.xaml.cs

In the following code, in order to print the contents of the FoodLogGrid, you first must create a new PrintDocument object. Next, you assign a name for the document, which in this case is just Food Log Entries. Most of the action takes place in the PrintPage event handler, which simply uses the PrintableArea object to stretch the FoodLogGrid to take up all available space. Then the PageVisual object is set to the actual FoodLogGrid. Finally, the Print method is called and this brings up the printer dialog and begins the printing operation.

```
protected void PrintEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    PrintDocument entries = new PrintDocument();
    entries.DocumentName = "Food Log Entries";
    entries.PrintPage += (se, ev) =>
    {
        FoodLogGrid.Width = ev.PrintableArea.Width;
        FoodLogGrid.Height = ev.PrintableArea.Height;
        ev.PageVisual = FoodLogGrid;
        ev.HasMorePages = false;
    };
    entries.Print();
    RightClickMenu.Visibility = Visibility.Collapsed;
}
```

Code snippet FoodLog.xaml.cs

Basically, the PrintPage event handler is hit just before the page actually prints. This is where you actually need to tell Silverlight what you're printing. Stretching the content is an optional step, so the most important thing to do is make sure the PageVisual object is set to the content you want printed. As mentioned earlier, this can be any object derived from UIElement.

In this particular example, you are only concerned about printing the FoodLogGrid, so there's only one formatted page to be concerned about. This is why the HasMorePages variable is set to false. If you needed to print a large amount of content and wanted to control exactly what appeared on each page, you could set HasMorePages to true and the PrintPage event handler code would hit again, so that you could format the next available page and set the PageVisual.

Again, this is a pretty simple interface and lacks some advanced formatting control — but it is a start. Don't be surprised if upcoming versions of Silverlight tweak the way this all works, adding more formatting options and controlling the printing process, in general.