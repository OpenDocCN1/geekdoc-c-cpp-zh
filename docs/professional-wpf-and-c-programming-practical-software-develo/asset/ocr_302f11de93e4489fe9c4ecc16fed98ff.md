The data itself can consist of anything that can be represented as a base Object. The corresponding data format is a string or Type that provides a hint about what format the data is in. Data objects support hosting multiple data/data format pairs; this enables a single data object to provide data in multiple formats.

Let's look at examples of how we can implement the Drag and Drop operations and their events for ListView control as follows.

# ListView control - XAML Code

```
```xml
<ListView
x:Name="listView1"
Height="400" VerticalAlignment="Top" Width="600"
AllowDrop="True"
Drop = "listView1_Drop"
DragEnter = "listView1_DragEnter" >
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
```

Here is a source code of the C# to determine the Drop event by using DataObject object if the folder name or file name are dropped on area of ListView control.

# Drop event - C# Code

```
```csharp
void listView1_Drop (object sender, DragEventArgs c)
{
```
```