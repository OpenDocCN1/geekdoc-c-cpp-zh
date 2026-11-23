

```csharp
{
    // Initializes the Paragraph object
    Paragraph paragraph = new Paragraph();
    // Read file content and assign to paragraph object
    paragraph.Inlines.Add(
        System.IO.File.ReadAllText(FileName));
    // Assign paragraph object into FlowDocument object
    FlowDocument document = new FlowDocument(paragraph);
    // Assign FlowDocument object into document viewer control
    documentViewer.Document = document;
}
```

Below is a screenshot of how the FlowDocumentScrollViewer control looks like.

![](img/f685298421d5753c51fd9d68f58028f7_329_0.png)

## Chapter 15: Drag and Drop Infrastructure

WPF provides a highly flexible drag and drop infrastructure which supports dragging and dropping of data within both WPF applications as well as other Windows applications.

> Note: The links below are provided for further information of Drag and Drop infrastructure: https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/drag-and-drop-overview

### 1. What is Drag and Drop Infrastructure?

Drag-and-drop Infrastructure commonly refers to a method of data transfer that involves using a mouse (or some other pointing device) to select one or more objects, dragging these objects over some desired drop target in the user interface (UI), and dropping them.

Drag and Drop can drastically improve the productivity and user experience of a software. Why some programmers provide drag and drop functionality in their applications is difficult.

### 1.1. Drag and Drop Operations

Drag-and-drop operations typically involve two parties: a drag source from which the dragged object originates and a drop target which receives the dropped object.

The drag source and drop target may be UI elements in the same application or a different application. The type and number of objects that can be manipulated with drag-and-drop is completely arbitrary.

- Drag-and-drop supports manipulating objects within a single application, or between different applications.
- Dragging-and-dropping between WPF applications and other Windows applications is also fully supported.

### 1.2. Drag and Drop Steps

For example, files, folders, and selections of content are some of the more common objects manipulated through drag-and-drop operations.

- Step 1. Detect a drag as a combination of MouseMove and MouseLeftButtonDown events, use PreviewMouseLeftButtonDown event
- Step 2. Find the data you want to drag and create a DataObject that contains the format, the data and the allowed effects, such as Data of WPF Controls, File or Folder, HTML...
- Step 3. Initiate the dragging by calling DoDragDrop()
- Step 4. Set the AllowDrop property to True on the elements you want to allow dropping:
  - Check the format and the data by calling GetDataPresent() on the event args argument.
  - If the data can be dropped, set the Effect property on the event args argument to display the appropriate mouse cursor.
- Step 6. When the user releases the mouse button the DragDrop event is called.
  - Get the data by calling the GetData() method on the Data object provided in the event args argument.
  - Add this data to WPF Controls.

### 2. Data Transfer

Drag-and-drop is part of the more general area of data transfer. Data transfer includes drag-and-drop and copy-and-paste operations.

A drag-and-drop operation is analogous to a copy-and-paste or cut-and-paste operation that is used to transfer data from one object or application to another by using the system clipboard.

Both types of operations require:

- A source object that provides the data.
- A way to temporarily store the transferred data.
- A target object that receives the data.

### 3. Drag-and-Drop Events

Drag-and-drop operations support an event driven model. Both the drag source and the drop target use a standard set of events to handle drag-and-drop operations.

### 3.1. Drag operation

This event occurs when an object is dragged into the drop target's boundary. This is so-called a bubbling event.

To start the drag operation, we have to detect a mouse move while the left mouse button is pressed.

- To do this we have to hook up handlers on the MouseMove and MouseLeftButtonDown events.

When the drag is initiated, we need to specify the data we want to drag.

- Example: data of the ListViewItem we dragged. We find the ListViewItem in the OriginalSource of the mouse event args.

### 3.2. Drop operation

This event occurs when an object is dropped on the drop target. This is a bubbling event.

To make an element be a drop location, set the AllowDrop property to true.

- When the user drags an item over the element, the DragEnter event is called.
- In this event you can analyze the data and decide if a drop is allowed or not.

When the user releases the mouse button the Drop event is called.

- The data is available in the DataObject provided in the DragEventArgs.

### 3.3. Events for Drag & Drop Operations

- The DragEnter event occurs when the data is dragged into the drop target's boundary.
- The DragOver event occurs continuously while the data is dragged over the drop target.
- The DragLeave event occurs when the data is dragged out of the target's boundary without being dropped.
- The Drop event occurs when the data is dropped over the drop target.

### 3.4. Data and Data Objects

Data that is transferred as part of a drag-and-drop operation is stored in a data object. Conceptually, a data object consists of one or more of the following pairs:

- An Object that contains the actual data.
- A corresponding data format identifier.

The data itself can consist of anything that can be represented as a base Object. The corresponding data format is a string or Type that provides a hint about what format the data is in. Data objects support hosting multiple data/data format pairs; this enables a single data object to provide data in multiple formats.

Let's look at examples of how we can implement the Drag and Drop operations and their events for ListView control as follows.

### ListView control - XAML Code

```xml
<ListView
x:Name="listView1"
Height="400" VerticalAlignment="Top" Width="600"
AllowDrop="True"
Drop="listView1_Drop"
DragEnter="listView1_DragEnter">
    <ListView.View>
        <GridView>
            <GridViewColumn Header="Name" Width="300"
            DisplayMemberBinding="{Binding Name}" />
            <GridViewColumn Header="Length" Width="50"
            DisplayMemberBinding="{Binding Length}" />
            <GridViewColumn Header="CreationTime" Width="100"
            DisplayMemberBinding="{Binding CreationTime}" />
            <GridViewColumn Header="LastWriteTime" Width="100"
            DisplayMemberBinding="{Binding LastWriteTime}" />
        </GridView>
    </ListView.View>
</ListView>
```

### Drop event - C# Code

```csharp
void listView1_Drop(object sender, DragEventArgs e)
{
    if (e.Data is DataObject && ((DataObject)e.Data).ContainsFileDropList())
    {
        foreach (string itemName in
            ((DataObject)e.Data).GetFileDropList())
        {
            if (Directory.Exists(itemName))
            {
                this.Title += itemName;
                FileInfo[] fileInfo = new DirectoryInfo(itemName).GetFiles();
                listView1.ItemsSource = fileInfo;
            }
        }
    }
}
```

Similarly, here is a source code of the C# to determine the DragEnter event by using DataObject object if the folder name or file name are dragged over area of ListView control.

### DragEnter event - C# Code

```csharp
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

