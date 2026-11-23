```
{
    writer.WriteLine($"{message} {i}");
    Task.Delay(500).Wait();
    }
    writer.WriteLine("end");
    }
}
```

When you run the application, the two tasks communicate and send data between the tasks.

# USING FILES AND STREAMS WITH THE WINDOWS RUNTIME

With the Windows Runtime, you implement streams with native types. Although they are implemented with native code, they look like .NET types. However, there’s a difference you need to be aware of: For streams, the Windows Runtime implements its own types in the namespace Windows.Storage.Streams. Here you can find classes such as FileInputStream, FileOutputStream, and RandomAccessStream. All these classes are based on interfaces, for example, IInputStream, IOutputStream, and IRandomAccessStream. You’ll also find the concept of readers and writers. Windows Runtime readers and writers are the types DataReader and DataWriter.

Let’s look at what’s different from the .NET streams you’ve seen so far and how .NET streams and types can map to these native types.

# Windows App Editor

Let’s create an editor starting with the Blank App (Universal Windows) Visual Studio template.

To add commands for opening and saving a file, a CommandBar with AppBarButton elements is added to the main page (code file WindowsAppEditor/MainPage.xaml):

```
<Page.BottomAppBar>
    <CommandBar IsOpen="True">
        <AppBarButton Icon="OpenFile" Label="Open" Click="{x:Bind OnOpen}" />
        <AppBarButton Icon="Save" Label="Save" Click="{x:Bind OnSave}" />
    </CommandBar>
</Page.BottomAppBar>
```

The TextBox added to the Grid fill receive the contents of the file:

```
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <TextBox x:Name="Text1" HorizontalTextAlignment="Left"
        AcceptsReturn="True" />
</Grid>
```

The OnOpen handler first starts the dialog where the user can select a file. Remember, you used the OpenFileDialog earlier. With Windows apps, you can use pickers. To open files, the FileOpenPicker is the preferred type. You can configure this picker to define the proposed start location for the user. You set the SuggestedStartLocation to PickerLocationId.DocumentsLibrary to open the user’s documents folder. The PickerLocationId is an enumeration that defines various special folders.

Next, the FileTypeFilter collection specifies the file types that should be listed for the user. Finally, the method PickSingleFileAsync returns the file selected from the user. To allow users to select multiple files, you can use the method PickMultipleFilesAsync instead. This method returns a StorageFile . StorageFile is defined in the namespace Windows.Storage. This class is the equivalent of the FileInfo class for opening, creating, copying, moving, and deleting files (code file WindowsAppEditor/MainPage .xaml.cs):

```
public async void OnOpen()
{
    try
```