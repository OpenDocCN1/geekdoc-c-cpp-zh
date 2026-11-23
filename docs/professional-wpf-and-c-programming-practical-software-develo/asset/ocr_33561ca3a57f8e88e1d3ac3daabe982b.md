Allow user to drag from one item in the left ListBox control to right ListBox control, you can create C# code in PreviewMouseLeftButtonDown event as follows.

```
PreviewMouseLeftButtonDown event – C# Code

private void listBox1_PreviewMouseLeftButtonDown (object sender,
    MouseButtonEventArgs e)
{
    //Step1
    ListBox listBox = e.Source as ListBox;
    object data = GetDataObject (
        listBox, e.GetPosition(listBox));
    if (data != null)
    {
        // get object out and stick an identifier
        DataObject dataObject =
            new DataObject ("XOKR", data);
        // Fill dataObject object into the ListBox
        DragDrop.DoDragDrop(listBox, dataObject, DragDropEffects.Move);
    }
}
```

The following is an example of a GetDataObject method that you see it in above example.

```
GetDataObject method – C# Code

private object GetDataObject (ListBox source, Point point)
{
    UIElement element = source.InputHitTest (point) as UIElement;
    if (element != null)
    {
        object data = DependencyProperty.UnsetValue;
        while (data == DependencyProperty.UnsetValue)
        {
}
```